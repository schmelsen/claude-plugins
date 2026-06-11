# End-of-Day Connector Sweep

Procedure for Mechanism 2 of the daily-log skill. Loads on demand when the scheduled task fires at 15:30 PT Mon-Fri, or when the user manually triggers the sweep.

## Goal

Produce a draft block of candidate log entries based on connector activity from today (00:00 local through the time the sweep runs). User reviews the draft, accepts/edits/drops items, and the survivors get appended to the Daily Note's `## Log` section.

## Time window

- Start: today, 00:00 local time.
- End: current time when the sweep runs.
- Do not look at previous days. Yesterday's missed activity stays missed; the user will log it explicitly via Mechanism 1 if it matters.

## Connectors to sweep

In order of signal density:

1. **Google Calendar** — `mcp__34c7f534-...__list_events` with `timeMin` = today 00:00, `timeMax` = now. Pull every event the user attended (status accepted, not declined). For each event, also check for an associated meeting notes doc in Google Drive (search `mcp__9fb8d0bd-...__search_files` for files modified today whose name contains the event title).
2. **ClickUp** — `mcp__308e1c10-...__clickup_filter_tasks` for tasks the user moved to a "done"-equivalent status today, plus `mcp__308e1c10-...__clickup_get_task_comments` for tasks the user commented on today, plus tasks the user created today. Use the workspace member resolution from `clickup_resolve_assignees` to identify the user.
3. **Gmail** — `mcp__592bdeef-...__search_threads` for threads where the user sent a message today. Filter to "substantive" replies (more than ~30 words, or threads that contain decision/commitment language). One-liners and FYI replies do not qualify.
4. **Google Drive** — `mcp__9fb8d0bd-...__list_recent_files` for files the user created or substantively edited today. Prioritize files in `/Meeting Notes/` or any folder name containing "notes" or "decisions".

If a connector errors or returns nothing, note it and proceed. Don't block on any single connector.

## Filter rules

These are the rules for what becomes a candidate entry. The goal is high signal-to-noise; year-end value of the log depends on this.

### Calendar

- **Skip**: routine 1:1s with no associated notes doc and no clear topic change in the title. (Heuristic: recurring events with the same title across weeks, no notes file, no description change.)
- **Skip**: blocked focus time, "do not disturb", "lunch", "commute", "OOO", "PTO".
- **Skip**: events the user declined.
- **Keep**: meetings with a notes doc that contains action items, decisions, or names of issues discussed.
- **Keep**: meetings whose title or description references a specific topic (vendor name, project name, decision, review).
- **Keep**: 1:1s with a notes doc that has substantive content.

### ClickUp

- **Keep**: tasks moved to `done` today. Tag `#log/shipped`.
- **Keep**: tasks the user created today, only if they're sub-projects or new initiatives (not routine to-dos). Heuristic: title length > 6 words OR has a description filled in.
- **Keep**: tasks the user commented on substantively today (comment length > 20 words). Tag depends on content.

### Gmail

- **Keep**: threads where the user's sent message contains decision language ("decided", "approved", "let's go with", "I'll", "we'll", "agreed", "commit"). Tag `#log/decision` or `#log/external` depending on counterparty.
- **Keep**: threads to/from external addresses (not @portlandleathergoods.com) with substantive user reply. Tag `#log/external`.
- **Skip**: internal status updates, "thanks", "got it", "sounds good", scheduling exchanges.

### Drive

- **Keep**: docs created today with > 200 words. Look at content to decide tag.
- **Keep**: meeting notes docs edited today (folder-based heuristic).
- **Skip**: docs the user only viewed.

## Dedup against existing log entries

Before presenting the draft, read today's Daily Note `## Log` section. For each candidate entry:

1. Extract the entry text (without timestamp and tags).
2. Compare against each existing entry text using token overlap.
3. If overlap > 60%, drop the candidate. The user already logged this earlier via Mechanism 1 or 3.

This matters. Re-presenting things the user already logged trains them to ignore the sweep.

## Draft format

Present in chat exactly like this:

```
Draft log entries for 2026-05-26 (00:00-15:30):

1. 09:30 #log/meeting Quarterly review with warehouse team, discussed capacity constraints
2. 11:45 #log/decision Approved Sarah's hiring plan for ops coordinator
3. 13:20 #log/shipped Closed out the Q1 budget reconciliation in ClickUp
4. 14:10 #log/external Replied to Acme contract redlines, agreed to liability cap at $2M

Connectors that errored: <list, if any>

Accept all / edit / drop specific ones?
```

Timestamps come from the source:
- Calendar: event start time.
- ClickUp: status-change time or comment time.
- Gmail: sent time of the user's reply.
- Drive: last edit time.

If a precise time isn't available, use the time the user took the action; if that's also unavailable, use the time the sweep runs.

## Handling user response

Accept natural language. Common patterns:

| User says | Action |
|---|---|
| "accept all" | Write all candidates as-is |
| "looks good" | Same as accept all |
| "drop 2 and 4" | Write the rest |
| "drop everything" | Skip silently, confirm `Nothing logged.` |
| "change 3 to 'Closed Q1 budget recon, sent to finance'" | Update entry 3 text, keep tag/timestamp, write |
| "retag 1 as decision" | Replace tags on entry 1, write |
| "remind me what entry 2 was" | Re-show the candidate, wait for further response |

If the user replies hours later or the next day, the draft is still valid. If the user hasn't responded by the time the next sweep would fire (next weekday 15:30 PT), offer one more time on next interaction: "Yesterday's sweep is still waiting — handle it now or skip?" If they skip, drop it.

## Idle/empty result

If after filtering there are zero candidates, say once:

```
Sweep complete. Nothing log-worthy found for 2026-05-26.
```

Do not pester. Do not propose marginal entries to fill space.

## Writing the accepted entries

Append each accepted entry to today's `## Log` section using the daily-log core writing logic (resolve path, ensure note exists, locate section, append). Entries go in order presented.

Confirm tersely: `Logged 3 entries.`
