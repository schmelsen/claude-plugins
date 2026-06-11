---
name: agenda-add
description: >
  Append an item to a meeting-specific agenda Google Doc in /Meeting Agendas/ in the user's
  Google Drive. Use whenever the user wants to capture a topic or talking point for a meeting
  on their Google Calendar. Trigger on "add X to the agenda for Y", "add X to tomorrow's Y",
  "capture X for the Y meeting", "put X on the Y agenda", or variants naming an item and a
  meeting. Also use for "share the agenda for Y with attendees" (sibling command that flips
  doc sharing to commenter access). The skill resolves Y on the calendar, finds or creates
  the agenda doc, dedups, regroups by theme at 4+ items, and archives recurring agendas on
  next touch. Handles meetings the user owns and meetings they only attend. Do NOT use for
  general task capture (use plg-tasks task-capture) or meeting notes/action items.
---

# Agenda Add Skill

Append an agenda item to a meeting-specific Google Doc. One skill, one job. The user invokes this from any chat context; the skill resolves the meeting, finds or creates the doc, writes the item, regroups, and confirms.

## Storage layout

- Drive folder: `/Meeting Agendas/` (create if missing, flat structure)
- Recurring meeting doc: `[Meeting Name] - Agenda`
- One-off meeting doc: `[Meeting Name] - YYYY-MM-DD`
- Index file: `/Meeting Agendas/.index.json` (binding cache + non-owner binding mechanism)
- All docs private by default. User flips sharing manually via the sibling "share" command.

## Prerequisites

This skill requires Google Calendar and Google Drive MCP tools. On first invocation each session, verify both are available. If either is missing, stop and say:

> This skill needs Google Calendar and Google Drive MCPs connected. Want me to search the connector registry for them?

Then call `mcp__mcp-registry__search_mcp_registry` with appropriate Google Workspace queries and suggest installs. Do not proceed without both connectors.

## Trigger parsing

Extract two things from the user's message:

**[x], the agenda item.** Take the user's wording verbatim. Do not rephrase or summarize. If the item contains a comma or a clause starting with "because", "since", or "especially", split at that point: everything before is the title, everything after is the context. Examples:

- "Add 'warehouse hiring update' to the agenda for ops sync" → title: `warehouse hiring update`, context: none
- "Add 'Q3 vendor pricing, especially Acme' to ops sync" → title: `Q3 vendor pricing`, context: `especially Acme`
- "Add 'review shipping rates because the audit flagged anomalies' to finance review" → title: `review shipping rates`, context: `the audit flagged anomalies`

Title is capped at 80 chars for display purposes; if the user's natural phrasing is longer, store it as-is and let it wrap.

**[y], the meeting name.** This may include a relative date qualifier ("tomorrow's standup", "next Monday's planning", "today's 1:1"). Strip the qualifier, remember it for date filtering.

## Meeting resolution

### Step 1: Apply relative date rules

Compute current local date and timezone. Resolve qualifiers:

- `today's [meeting]` → date filter: today
- `tomorrow's [meeting]` → date filter: today + 1 day
- `yesterday's [meeting]` → date filter: today - 1 day (this is a past-meeting case, see archival rules)
- `this [weekday]'s [meeting]` → next occurrence of that weekday in current week (Mon-Sun). If already past in this week, fall to next week and confirm with user.
- `next [weekday]'s [meeting]` → that weekday in the following week
- `[weekday]'s [meeting]` (no this/next) → next occurrence (this week or next, whichever comes first)
- No qualifier → no date filter, use the standard search window below

### Step 2: Search calendar

Standard search window: events with title matching [y] (case-insensitive substring match) in the range `now - 24 hours` through `now + 30 days`. If a date filter was set in Step 1, restrict the window to that date.

### Step 3: Disambiguate

- Zero matches → no meeting found. Offer to create (see "Creating a new meeting" below). If a date filter was set, mention the closest candidate found outside that filter: "No 'standup' on 2026-05-23. The closest match was 'Daily Standup' on 2026-05-22. Add to that instead, or create a new meeting?"
- Exactly one match → use it. No echo needed.
- Multiple matches (same title, different occurrences) → pick the soonest future instance. Echo in the confirmation: "Added to Ops Sync on Mon May 25 09:00 PT."
- Recurring series matches → bind to the series, not a single instance. One persistent doc per series.

### Step 4: Detect ownership

Compare `event.organizer.email` against the user's email (`andy@portlandleathergoods.com`). If equal, user is the owner. If not, user is an attendee only. Store this on the binding for later use.

## Creating a new meeting

If no match found and the user wants to create:

Ask in one message:

> No meeting named "[y]" found. Want to create it? Give me a date/time. Defaults I'll apply if you don't override: 30 min duration, just you on the invite, Google Meet link, primary calendar.

If the user confirms but omits the time, ask once more for the time only.

Create the event with:
- Title: [y] (verbatim)
- Start/end: as specified
- Duration default: 30 min
- Attendees default: just the user
- Conferencing: Google Meet auto-added
- Calendar: primary
- Description: will be populated with the agenda doc URL after the doc is created (next step)

After event creation, proceed to doc creation. The user is the organizer of any meeting created this way, so ownership detection returns true.

## Doc lookup and creation

### Lookup order

1. **Index file (`.index.json`)**: read it, look for a binding matching `event_id` (or `series_id` for recurring). If found, use that `doc_id`.
2. **Event description**: if the user owns the event, scan the description for a docs.google.com URL. If found, use it.
3. **Filename search**: search `/Meeting Agendas/` for a file matching the naming convention for this meeting. If found, use it.
4. **Create**: if none of the above found a doc, create a new one.

### Creating the doc

- Folder: `/Meeting Agendas/`. If the folder doesn't exist in the user's Drive root, create it.
- Filename: `[Meeting Name] - Agenda` for recurring series, `[Meeting Name] - YYYY-MM-DD` for one-offs (date is the meeting's start date)
- Sharing: private (owner only)
- Initial contents: see `references/agenda-template.md`

### Index update

After any create or first-touch lookup, update `/Meeting Agendas/.index.json` with the binding. See `references/index-schema.md` for the schema.

### Owner-only: paste doc URL into event description

If the user owns the event and the description does not already contain the doc URL, append it:

```
Agenda: https://docs.google.com/document/d/{doc_id}/edit
```

Skip this step entirely for non-owned events (API will reject the write).

## Archival check (recurring meetings only)

Before appending the new item, check whether archival is needed.

Read the doc. If the `## Agenda` body is non-empty AND `now > previous_meeting_end_time`:

1. Cut the entire content under `## Agenda` (preserving sub-headings and bullets)
2. Move it under `## Archive` as a new dated subheading: `### YYYY-MM-DD` where YYYY-MM-DD is the previous meeting's date
3. New `## Archive` entries go at the top (most recent first), below the `## Archive` heading
4. Reset `## Agenda` body to empty (no sub-sections, ready for new content)
5. Update the "Next occurrence" metadata line at the top of the doc to the next scheduled instance

If the meeting hasn't ended yet ("meeting in progress" counts as future), do not archive. Just append normally.

For one-off meetings: no archival logic. Past-dated additions go straight into the existing body with a `(added post-meeting)` marker.

## Past-meeting additions

If the user says "yesterday's [meeting]" or otherwise references a meeting that already ended:

- For recurring meetings: locate the matching `### YYYY-MM-DD` subheading under `## Archive`. Append the item there with `(added post-meeting)` suffix. If no matching archive subheading exists (the meeting happened but no agenda was ever recorded for it), create the subheading and add the item.
- For one-off meetings: append to the existing `## Agenda` body with `(added post-meeting)` suffix. No archival.

## Duplicate detection

Before appending, compare the new item title against existing items in the doc (both current agenda and recent archive entries within the last 14 days).

Compute semantic similarity. If similarity to any existing item exceeds a soft threshold (roughly: same key nouns and verbs, or paraphrase of the same concept), pause and ask:

> Looks like this might overlap with "[existing item title]" (captured [timestamp]). Add as new, merge into existing, or skip?

User responses:
- "add" or no response within the same turn → append as a new item
- "merge" → append the new title text as additional context under the existing item (preserve existing context if any)
- "skip" → do nothing, confirm with "Skipped, kept existing."

Below the soft threshold, just append. No prompt.

## Appending the item

Format for a new item:

```
- [title] (captured YYYY-MM-DD HH:MM)
  Context: [optional context line, omitted entirely if no context]
```

Timestamp is local time when the add happened. Run `date "+%Y-%m-%d %H:%M"` via bash if needed.

## Theme-based regrouping

After appending, count total items in the `## Agenda` section (current, not archive).

**If total items < 4**: flat list under `## Agenda`. No sub-headings.

**If total items >= 4**: read all item titles + contexts, group into 2-5 themed sub-sections under `## Agenda`. Each sub-section is a `### Theme Name` heading. Theme names should be:

- Inferred from actual item content (not a fixed taxonomy)
- 1-4 words long
- Descriptive of what links the items in that section (examples: "Hiring & Headcount", "Q3 Budget", "Vendor Renewals", "Operational Issues", "Strategic Decisions")
- Renamed freely as content evolves (if the theme that grouped items no longer fits, rename it)

Place items under their best-fit theme. If an item could fit multiple themes, prefer the most specific. If no other items relate to a given item, give it its own theme or pair it with the closest neighbor.

Themes are not persistent state; they get recomputed on every add. Don't worry about preserving previous theme names if the new content makes a different grouping clearer.

## Sibling command: share the agenda

Trigger phrases: "share the agenda for [y] with attendees", "share [y] agenda", "open up the [y] agenda".

Behavior:
1. Resolve [y] using the same lookup logic
2. Find the doc via the index
3. Fetch the calendar event's attendee list
4. Set Drive permissions: commenter access for each attendee email
5. Confirm: "Shared [doc name] with N attendees as commenters."

If the user owns the doc but not the event (non-owned meeting case), this still works because doc sharing is independent of event ownership. The attendee list comes from the calendar event regardless.

## Confirmation

One-line confirmation after a successful add. Identical wording for owned and non-owned meetings:

> Added to [Meeting Name]. ([doc URL])

If multiple matches were disambiguated, include the date/time of the resolved instance:

> Added to Ops Sync on Mon May 25 09:00 PT. ([doc URL])

Do not summarize what you did. Do not echo the item back. Do not list other items in the agenda.

## Failure handling

Fail fast, no partial writes:

- Calendar lookup fails → tell the user, name the step, stop
- Doc create fails → tell the user, stop
- Doc edit fails → tell the user the doc was created (or not) but the item didn't land, stop
- Event description update fails on an owned meeting → doc and item are fine, mention the description couldn't be updated and offer to retry

Never silently retry. Never leave the doc in a half-edited state. If something fails mid-write, surface it.

## Multiple items in one message

If the user provides multiple items in one message ("add X, Y, and Z to the agenda for ops sync"), process them sequentially: dedup-check each, append each, then run regrouping once at the end. Single confirmation message at the end.

## Edge cases

- Meeting in progress (started, not ended): treat as future for archival purposes. Append normally.
- Series flips ownership (user becomes organizer after the fact): re-check ownership on every invocation; if it flips, paste doc URL into the event description on next add.
- User edits the doc manually outside the skill: respect their structure on next add. If they renamed sections, keep their names; only regroup if their structure clearly broke (e.g., orphaned bullets at the wrong indent level).
- Index file is missing or corrupt: rebuild it on next add by scanning the folder and matching filenames to calendar events.
- Doc was deleted from Drive: detect on lookup (404 from Drive), remove the stale index entry, treat as "doc not found" and create a new one.

## References

- `references/agenda-template.md`: full template text for recurring and one-off docs
- `references/index-schema.md`: `.index.json` structure and field definitions
