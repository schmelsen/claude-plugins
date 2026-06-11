---
name: daily-log
description: >
  Append accomplishment-log entries to the `## Log` section of Andy's Obsidian Daily Notes
  at /Users/andynelsen/Documents/Brian/Daily Notes/YYYY/MM/YYYY-MM-DD.md. Use this skill
  whenever the user wants to log something they did, decided, shipped, learned, or handled
  during the day. Trigger on phrases like "log that...", "log this:...", "add to log:...",
  "for the log:...", "log a decision:...", "log a meeting:...", "log for yesterday:...",
  "log for 2026-MM-DD:...", "I just shipped X", "log: I closed the X deal", or any variant
  where the user is recording an accomplishment, decision, meeting, person-management
  moment, unblocking, learning, or external interaction. Also use when the scheduled
  end-of-day connector sweep fires, or when task-update finishes marking a task done and
  the user wants to log the completion.
---

# Daily Log Skill

Append structured log entries to the `## Log` section of today's Daily Note (or a specified date's note). Entries serve as performance-review ammunition at year-end; daily-momentum is a side effect. The log is activity-level (decisions, shipped items, substantive meetings, people moments, unblockings, learnings, external interactions) and explicitly excludes trivia.

## Vault details

- Daily Note path pattern: `/Users/andynelsen/Documents/Brian/Daily Notes/YYYY/MM/YYYY-MM-DD.md`
- Template: `/Users/andynelsen/Documents/Brian/Templates/Daily Note.md`
- Target section heading: `## Log` (case-insensitive; any heading whose text contains "log" is acceptable if the canonical one is missing)

## Entry format

Every entry is a single markdown list item. The format is:

```
- HH:MM #log/tag [#log/tag2 ...] Entry text
```

- `HH:MM` is 24-hour local time when the entry is written. Use `--:--` for backdated entries where the original time is unknown.
- Tags use the `#log/<category>` Obsidian-nested style so they're queryable across the vault (`tag:#log/decision` will surface every decision logged in a year).
- One or more tags allowed; primary tag first. When multi-tagging, separate tags with a single space.
- Entry text is one line, no trailing punctuation required. Sentence-case, past-tense by default.

### Tag vocabulary (fixed)

| Tag | Use for |
|---|---|
| `#log/shipped` | Finished or delivered a concrete thing |
| `#log/decision` | Made a call worth remembering |
| `#log/meeting` | Substantive meeting where something specific happened |
| `#log/people` | Coaching, feedback, hiring, performance conversations |
| `#log/unblocked` | Solved a problem, removed a blocker, fixed something on fire |
| `#log/learned` | Learned something non-obvious about the business, person, vendor, market |
| `#log/external` | Vendor/customer/partner interaction worth remembering |

Do not invent new tags. If something doesn't fit, pick the closest match and lean on the entry text.

## Mechanisms

This skill is invoked through three pathways. They share the same write logic but differ in how the entry is sourced.

### Mechanism 1: Explicit chat capture

Triggered by phrases like "log that...", "log this:...", "add to log:...", "for the log:...".

Pipeline:

1. Parse the user's message to extract: (a) target date, (b) raw entry content.
   - If the message contains "for yesterday", use today minus one day.
   - If the message contains "for YYYY-MM-DD" or "for <weekday>", resolve to that date.
   - Default: today.
2. Pick tag(s). Use the tag vocabulary above. Be willing to multi-tag when warranted (e.g., a meeting where a decision was made gets `#log/meeting #log/decision`). If genuinely ambiguous (the entry could plausibly be 2+ categories with no clear primary, or no category fits well), ask the user once: "Tagging this as `<best guess>`. Sound right, or different tag?"
3. Lightly clean the phrasing: past-tense verbs, sentence case, drop filler ("um", "I just", "basically"). Do not add information that isn't there. Do not embellish.
4. Compose the entry line per the format above.
5. Write it (see "Writing logic" below).
6. Confirm tersely: `Logged.` or `Logged to 2026-05-24.` for backdated.

**Example transformations:**

| User says | Entry written |
|---|---|
| "log that I paused the X initiative until Q3 because of warehouse capacity" | `- 14:32 #log/decision Paused X initiative until Q3 due to warehouse capacity` |
| "log meeting with the warehouse team, we agreed to push back on the carrier change" | `- 10:15 #log/meeting #log/decision Met with warehouse team, agreed to push back on the carrier change` |
| "for the log: closed the Acme contract" | `- 16:01 #log/shipped Closed the Acme contract` |
| "log for yesterday: 1:1 with Sarah, restructured her team" | `- --:-- #log/people Had 1:1 with Sarah, restructured her team` |

### Mechanism 2: End-of-day connector sweep

Fired by a scheduled task at 15:30 PT, Mon-Fri. May also be triggered manually with "run the end-of-day sweep", "do the daily log sweep", or "sweep my day".

Steps:

1. Read `references/connector-sweep.md` for the full sweep procedure (what each connector returns, filter rules, dedup logic, draft format).
2. Present the draft block to the user in chat using the format described in that reference.
3. Accept user response in natural language ("accept all", "drop #2", "change #3 to ..."), apply edits, write final entries.

### Mechanism 3: Task-completion hook

When `plg-tasks:task-update` transitions a task to `status: done`, that skill calls this one to offer logging. The offer prompt is:

```
Task marked done. Log this as #log/shipped? (yes / no / edit)
```

Logic:

1. Read the just-completed task file. Pull `title` and `project` from frontmatter.
2. If frontmatter has `log_on_done: false`, skip silently (don't prompt).
3. Default proposed entry: `- HH:MM #log/shipped <title>`. If the task has a `project` field, append ` (project: <project>)`.
4. On `yes`: write the entry. Confirm `Logged.`.
5. On `no`: do nothing. No confirmation needed.
6. On `edit`: show the proposed entry, accept a rewritten version from the user, then write.

Only fires on transitions to `done`. Not `blocked`, not `someday`, not `archived`.

## Writing logic

This is the shared core. Every mechanism funnels through these steps.

1. **Resolve the Daily Note path** for the target date: `/Users/andynelsen/Documents/Brian/Daily Notes/YYYY/MM/YYYY-MM-DD.md`. Compute year and month from the date.
2. **Ensure the note exists.** If the file does not exist:
   - Read `/Users/andynelsen/Documents/Brian/Templates/Daily Note.md`.
   - Substitute `{{date:YYYY-MM-DD}}` with the target date and `{{date:dddd}}` with the weekday name (Monday, Tuesday, etc.).
   - Write the new file. Create parent directories as needed.
3. **Locate the Log section.** Read the file. Find a heading matching `^## Log\s*$` (case-insensitive). If not found, find any line matching `^##\s+.*log.*$` case-insensitive. If still not found, append `\n## Log\n` to the end of the file and use that.
4. **Dedup check (Mechanism 1 only).** Read existing entries in the Log section. If a fuzzy match exists (>80% token overlap with the proposed entry text, ignoring tags and timestamp), ask the user: "Looks like you already logged: `<existing>`. Add anyway?" Default to skip if user says no.
5. **Append the entry.** Insert as the last line under the Log section, before the next `## ` heading (if any) or at end of file. Preserve any existing content in the section untouched (this skill is additive only; it never deletes or rewrites pre-existing entries).
6. **Confirm tersely.** One line: `Logged.` or `Logged to 2026-05-24.` Do not summarize what was logged unless asked.

## Edge cases

- **No Daily Note exists for today:** create from template (step 2 above), then write.
- **Log section missing:** append it. Existing free-form content above stays put.
- **Log section renamed:** detect any `## ` heading containing "log" (case-insensitive) and use it.
- **Pre-existing manual entries in Log section:** never touched. New entries appended below.
- **Backdating:** explicit "for yesterday" or "for YYYY-MM-DD" in the trigger phrase. Timestamp `--:--`.
- **Duplicate via mechanism 1:** fuzzy match, prompt to confirm.
- **Sweep finds an entry already logged via mechanism 1:** dedup in the sweep procedure (see `references/connector-sweep.md`); do not propose it.
- **Connectors down during sweep:** sweep proceeds with available ones, notes which were skipped.
- **Travel / timezone:** the scheduled task fires at 15:30 PT regardless of user's local time. Timestamps in entries always use the local time of the machine running the skill.
- **No refusal logic.** If the user asks to log something, log it. Do not second-guess content.

## Confirmation style

Terse. The user wrote the entry; they don't need a recap. Acceptable confirmations:

- `Logged.`
- `Logged to 2026-05-24.`
- `Logged. Tagged #log/decision #log/external — let me know if you want different tags.`

Unacceptable:

- "I've successfully logged your entry to today's Daily Note. The entry reads: ..."
- Anything with an emoji.
- Multi-line summaries.

## When NOT to use this skill

- The user is capturing a future task or idea, not recording something that happened. Use `plg-tasks:task-capture` instead.
- The user wants to add to a meeting agenda. Use `plg-meetings:agenda-add`.
- The user wants to update an existing task's status or log progress on a specific task. Use `plg-tasks:task-update`.
- The user wants to write a daily note section other than `## Log` (e.g., notes, tasks). This skill only writes to the Log section.

## Reference files

- `references/connector-sweep.md` — Procedure for Mechanism 2 (end-of-day sweep). Loads on demand when running the sweep.
- `references/tag-picking.md` — Examples and disambiguation guidance for choosing tags. Load if you find yourself uncertain about which tag fits.
