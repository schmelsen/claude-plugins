---
name: task-sweep-connectors
description: >
  Sweep connected sources (Gmail, Google Calendar, Google Drive meeting notes) for the
  last N days of activity and seed Andy's ClickUp inbox (Personal List 901103548796) with
  raw INBOX tasks, one per atomic action item. Use this skill when the user says "sweep my
  connectors", "pull recent activity into my inbox", "find outstanding items from last
  week", "scan my email and calendar for tasks", "seed my inbox from recent activity",
  "do a connector sweep", or any similar phrase. Default window is 14 days; any range on
  request. Dedupes against open ClickUp tasks across the task universe so re-runs don't
  pile up duplicates. ClickUp is the destination, never a source.
---

# Task Sweep Connectors Skill

Pull recent activity from Gmail, Calendar, and Drive, extract atomic outstanding action items, and create them as INBOX tasks in the Personal List. This is the "fill my plate from what's happened" workflow.

ClickUp's role changed in v1.0.0: it is the destination. Existing ClickUp tasks are consulted only for dedupe. Never create inbox items from ClickUp tasks.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List (destination): `901103548796`
- Technology space (dedupe scope): `90114184448`
- Sweep audit log: `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep.log`
- Sweep blacklist: `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep-blacklist.yaml` (managed by `task-blacklist`)
- Fallback queue: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-queue.md`

## When to use

On demand only. Do not run automatically. Do not chain after the morning briefing unless the user explicitly asks.

## Pre-flight

1. Determine the window. Default 14 days; "last week" = 7, "last month" = 30, etc.
2. Build the dedupe corpus from ClickUp: `clickup_filter_tasks` over `list_ids: ["901103548796"]` and `space_ids: ["90114184448"]` with `statuses: ["INBOX", "ACTIVE", "BLOCKED", "SOMEDAY"]` (explicit statuses, because DONE is a Done-group status and stays "open" for include_closed purposes), plus a second pass with `include_closed: true` and `date_done_from: <window start>` so recently completed and closed work isn't re-added. Collect task names.
3. Flush the fallback queue: for each unflushed line in `.clickup-queue.md`, create an INBOX task per the queue-flush rules in task-capture Step 3 (metadata lines included), then flip the line to `- [x]`. Flushed items join the dedupe corpus as open tasks.
4. Normalize the corpus: lowercase, strip punctuation, collapse whitespace.
5. Load the blacklist if present; parse `entries`, group by `scope`. Missing or empty file: proceed silently with an empty blacklist. Match semantics below.

## Blacklist

Two layers: inside subagent extraction (so the LLM skips items the user explicitly doesn't want), and a post-extraction backstop.

### Match semantics

- `pattern` wrapped in `/slashes/`: Python regex, `re.IGNORECASE`.
- Otherwise: case-insensitive substring.

Scopes:

- `gmail_subject`: thread subject
- `gmail_sender`: from-address
- `calendar_title`: event summary
- `drive_title`: file title
- `clickup_name`: retained for schema compatibility; unused now that ClickUp isn't a source
- `bullet_text`: extracted item description (backstop only)
- `any`: every layer, every field

An item is blacklisted if ANY applicable entry matches. Entries are OR'd.

### Layer 1: subagent prompt injection

Append a "Skip the following" block to each per-source subagent prompt, listing every entry whose scope applies to that source (plus `any` entries), one bullet per rule.

### Layer 2: post-extraction backstop

After combining subagent outputs, filter every candidate: `bullet_text` and `any` patterns against `description`; source-scope patterns against the `source` field. Drop matches; count as `blacklisted` for the audit log.

## Step 1: Query connectors in parallel

Issue all queries in a SINGLE message with multiple tool calls.

### Gmail

Tool: `mcp__592bdeef-1742-4229-ab74-1dce4b8a4ab0__search_threads`

Query: `newer_than:{N}d in:inbox -category:promotions -category:social -category:updates`. PageSize 50.

### Google Calendar

Tool: `mcp__34c7f534-9bc8-4c46-addd-137d1d5b9246__list_events`

Window: `{N} days ago 00:00:00` to `today 23:59:59`, local time. PageSize 100.

### Google Drive (meeting notes)

Tool: `mcp__9fb8d0bd-8685-4d84-a0f3-2791e8831f31__search_files`

Query: `modifiedTime > '{ISO_DATE}T00:00:00Z' and (title contains 'notes' or title contains 'meeting' or title contains '1:1' or title contains 'sync')`. PageSize 30.

### Jira (opt-in only)

Only if the user explicitly asks ("include Jira this time"): `mcp__f1ff5246-dfff-4406-9320-325ead4a7b66__searchJiraIssuesUsingJql` with `(assignee = currentUser() OR reporter = currentUser()) AND updated >= -{N}d AND statusCategory != Done ORDER BY updated DESC`.

Do NOT query ClickUp as a source under any circumstances.

## Step 2: Handle oversized responses with subagents

When a tool returns "result exceeds maximum allowed tokens. Output has been saved to /var/folders/...", spawn a general-purpose subagent per saved file:

```
Read this saved {Gmail|Calendar|Drive} tool output: {SAVED_PATH}

It is JSON with schema {threads|events|files: [{...}]}. Probe first with jq to learn the actual shape, then read fully.

The user is andy@portlandleathergoods.com, CEO/owner of Portland Leather Goods. Identify EVERY discrete outstanding action item, follow-up, ask, or commitment that involves Andy from the last {N} days. Be liberal: if it sounds like an open loop, include it.

For each item, extract:
- A concise plain-English description, written as Andy would type into an inbox (terse, action-oriented)
- Source identifier ({thread subject, meeting title, file title})
- Source date (YYYY-MM-DD of the email/meeting/edit)
- An inferred project from this list: legal, vendor-ops, product, marketing, ops, hr, exec-team, finance, security, ceo-comms

Return strict JSON only, no prose:
[{"description": "...", "source": "...", "source_date": "...", "inferred_project": "..."}, ...]

Skip pure marketing/promotional/automated/notification items.

ADDITIONAL SKIP RULES (from user's blacklist):
{BLACKLIST_RULES_FOR_THIS_SOURCE}
```

Substitute `{BLACKLIST_RULES_FOR_THIS_SOURCE}` with applicable entries as bullets, or `(none)`. Spawn subagents in parallel.

## Step 3: Combine and dedupe

### Pass 1: cross-source dedupe

Two items match if normalized descriptions overlap significantly (lowercase, strip stopwords, bigram overlap >= 60%). Keep the more specific source (Drive meeting note beats generic calendar entry; explicit Gmail thread beats both).

### Pass 2: dedupe against ClickUp

Compare each survivor against the corpus from pre-flight (open task names, recently completed task names, queued captures). Same fuzzy match. Matched → drop; it's already tracked. This is the load-bearing dedupe: re-running tomorrow must NOT re-add items still sitting in INBOX or clarified into active tasks.

### Pass 3: blacklist backstop

Apply the backstop filter. Count drops separately from dedupe. Frequent hits here mean the prompt injection isn't sticking and the pattern may need tightening.

## Step 4: Create INBOX tasks

For each surviving item, `clickup_create_task`:

- `list_id`: `901103548796`
- `name`: the description, verbatim
- `status`: `INBOX`
- `description`:

  ```
  Source: <source> (<gmail|calendar|drive>)
  Source date: <source_date>
  Project hint: <inferred_project>
  ```

ClickUp creation dates cannot be backdated, so `Source date:` is what the briefing's aging logic reads. `Project hint:` is what task-clarify's Q2 reads.

Create tasks in parallel batches. If a creation fails after one retry, append that item to `.clickup-queue.md` in the queue format defined in task-capture, using the item's source date as the line timestamp and the project hint in trailing brackets:

```
- [ ] <source_date> 00:00 — <description> [<inferred_project>]
```

Count it as `queued`. A later flush reconstructs the `Source date:` and `Project hint:` lines from this, so nothing is lost in the round-trip.

## Step 5: Log the sweep

Append to `.sweep.log`:

```
<ISO datetime> | window=<N>d | candidates=<X> | deduped=<Y> | blacklisted=<B> | created=<Z> | queued=<Q>
```

`blacklisted` counts Pass 3 drops only. Empty blacklist → `blacklisted=0`.

## Step 6: Report to user

One paragraph, terse:

```
Swept the last {N} days. Pulled {X} raw signals from Gmail/Calendar/Drive.
After dedupe: {Z} new inbox tasks created, {Y} dropped as already tracked, {B} dropped by blacklist.
New items span {project_list}. Run "my briefing" or "clarify my inbox" to triage.
```

Omit the blacklist clause if `B == 0` and the blacklist file is empty; if entries exist, report `0 dropped by blacklist` so the user knows it ran. Mention `queued` only if nonzero. Don't list items individually.

## Behavior rules

- Query all three default sources. If one fails or is unauthenticated, note it in the report and proceed with the others. Jira is opt-in. ClickUp is never a source.
- The user is highly technical. Skip preamble. Don't explain dedupe.
- Never use em-dashes in prose.
- Zero new items: "Sweep complete. No new items after dedupe." Don't pad.
- Subagent returns invalid JSON: retry once with a stricter prompt ("output ONLY a JSON array"). Fails again → drop that source, continue, note it.
- Blacklist YAML fails to parse: log `blacklist_error=<message>` to `.sweep.log`, proceed with empty blacklist, mention it in the report.

## Project taxonomy (hints only)

`legal`, `vendor-ops`, `product`, `marketing`, `ops`, `hr`, `exec-team`, `finance`, `security`, `ceo-comms`. These are capture-time hints; the real project assignment happens at clarify time when the task moves to a Technology folder. No fit → omit the `Project hint:` line.

## Edge cases

- Connector access revoked mid-sweep: report which failed, continue with the rest.
- Opaque calendar title ("Sync", "Catch-up") with no description: infer from attendees if visible; otherwise emit "follow up on <title> from <date>" and let triage sort it.
- Long Gmail back-and-forth: ONE item per thread by default (most recent open ask). Multi-item only for genuinely parallel open loops.
- Meeting note with zero captured next-steps: still emit one item: "follow up on open items from <meeting title> <date>".
- Very short window (1-2 days) producing a flood: don't truncate. The user asked for it.
- Over-broad blacklist (Pass 3 drops > 25% of candidates): flag in the report: "blacklist dropped {B}/{X} candidates this run, may be over-broad". Don't refuse to run.
- Personal List missing INBOX status: stop before creating anything, point to MIGRATION.md.
