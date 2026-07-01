---
name: task-sweep-connectors
description: >
  Sweep connected sources (Google Calendar, Google Drive meeting notes, Slack mentions
  and DMs; Gmail via the task-sweep-gmail skill) for recent activity and seed Andy's
  ClickUp inbox (Personal List 901103548796) with raw INBOX tasks, one per atomic action
  item. Use this skill when the user says "sweep my connectors", "pull recent activity
  into my inbox", "find outstanding items from last week", "scan my calendar for tasks",
  "check Slack for things I owe people", "seed my inbox from recent activity", "do a
  connector sweep", or any similar phrase. By default the window is incremental: only
  what is new since the last sweep (read from the audit log), falling back to 14 days on
  the first run; any explicit range on request. Dedupes against open ClickUp tasks across
  the task universe so re-runs don't pile up duplicates. ClickUp is the destination,
  never a source.
---

# Task Sweep Connectors Skill

Pull recent activity from Calendar, Drive, and Slack, extract atomic outstanding action
items, and create them as INBOX tasks in the Personal List. This is the "fill my plate
from what's happened" workflow. Gmail is owned by the `task-sweep-gmail` skill (v4.0.0);
this skill checks Gmail coverage and delegates rather than scanning Gmail itself. Slack
is scanned directly here (narrow signal: mentions of Andy plus DMs to him), the same way
Calendar and Drive are.

ClickUp is the destination. Existing ClickUp tasks are consulted only for dedupe.
Never create inbox items from ClickUp tasks.

Read SPEC.md at the plugin root for system-wide terminology and shared conventions.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Slack tools: resolve the prefix at runtime (it is session-specific); logical names
  `slack_search_public_and_private` (mention + DM search), `slack_read_thread` (thread
  context). Andy's Slack user ID: `U055SAT6ZNY` (the search tool's own description echoes
  the logged-in user id, so confirm the prefix resolved to Andy's workspace by checking it
  reports `U055SAT6ZNY`). Workspace: `portlandleather.slack.com`.
- Personal List (destination): `901103548796`
- Technology space (dedupe scope): `90114184448`
- Andy's ClickUp user ID: `75395581` (`andy_user_id` in `.clickup-config.yaml`; SPEC.md Assignment rule)
- Sweep audit log: `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep.log`
- Sweep blacklist: `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep-blacklist.yaml` (managed by `task-blacklist`)
- Fallback queue: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-queue.md`
- Gmail coverage marker: `/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-triage-state.json` (written by `task-sweep-gmail`)

## When to use

On demand, or via the `daily-connector-sweep` scheduled task (9:00am daily). Do not
chain after the morning briefing unless the user explicitly asks.

## Pre-flight

1. Determine the window.
   - If the user gave an explicit range, use it ("last week" = 7, "last month" = 30, etc.).
   - Otherwise the window is incremental. Read the last line of `.sweep.log`, parse its
     leading ISO datetime as `last_sweep`. Window start = `last_sweep` minus a 6-hour overlap
     pad (re-pulls a small margin so items landing right at the boundary aren't missed; the
     dedupe passes drop the re-pulled overlap). Convert the resulting span to whole days,
     rounding up, for the connector queries that take a day count; pass the exact timestamp
     where a tool accepts one.
   - First run ever (no `.sweep.log` or no parseable line): fall back to 14 days.
2. Gmail coverage check. Read `last_run_iso` from `.gmail-triage-state.json`. If it is
   older than this sweep's window start (or the file is missing), invoke
   `task-sweep-gmail` in **task-only mode** now, before the Calendar/Drive queries, and
   share this sweep's dedupe corpus with it. If Gmail is already covered, skip; do not
   scan Gmail from this skill under any circumstances.
3. Build the dedupe corpus from ClickUp per the shared convention in SPEC.md. CRITICAL:
   status values in `clickup_filter_tasks` are case-sensitive and the live workspace uses
   lowercase. Passing `["INBOX", ...]` silently returns zero tasks, empties the corpus,
   and makes the sweep re-create everything.
   - Open pass: `clickup_filter_tasks` over `list_ids: ["901103548796"]` and
     `space_ids: ["90114184448"]` with `statuses: ["inbox", "active", "blocked", "someday"]`
     (lowercase; explicit because `done` is a Done-group status that stays "open" for
     include_closed purposes).
   - Recently-closed pass: a second call with `include_closed: true` and
     `date_done_from: <window start>` so recently completed work isn't re-added.
   - Zero-count guard: if the open pass returns `count: 0`, re-run WITHOUT the
     `statuses` filter (same list and space scope) and collect names from that instead.
     A genuinely empty task universe is unlikely; zero almost always means the status
     strings didn't match. Never proceed to creation on an unverified empty corpus.
   - Collect task names from both passes (deduped) as the corpus.
4. Flush the fallback queue: for each unflushed line in `.clickup-queue.md`, create an
   INBOX task per the queue-flush rules in task-capture Step 3 (metadata lines included),
   then flip the line to `- [x]`. Flushed items join the dedupe corpus as open tasks.
5. Normalize the corpus: lowercase, strip punctuation, collapse whitespace.
6. Load the blacklist if present; parse `entries`, group by `scope`. Missing or empty
   file: proceed silently with an empty blacklist. Match semantics below.

## Built-in ignores (always skip)

Plugin-level skip patterns that ship with the skill and apply on every run, independent
of the user's `.sweep-blacklist.yaml`. Gmail-subject built-ins (TrueVault Polaris
Privacy Request notifications) are owned by task-sweep-gmail and enforced there; this
skill does not scan Gmail. As a cross-source backstop, drop any extracted candidate
whose `description` matches these patterns (regex, `re.IGNORECASE`), in case a Polaris
notification surfaces via Drive or Slack:

- `/\[TrueVault Polaris\]/`
- `/(CCPA|privacy)\b.*request\b.*added to polaris/`

Built-in matches drop the candidate and count toward the same `blacklisted` total as
user-blacklist drops (Step 5 `blacklisted=` field, Pass 3 counting).

## Blacklist

Two layers: inside subagent extraction (so the LLM skips items the user explicitly
doesn't want), and a post-extraction backstop.

### Match semantics

- `pattern` wrapped in `/slashes/`: Python regex, `re.IGNORECASE`.
- Otherwise: case-insensitive substring.

Scopes:

- `gmail_subject`, `gmail_sender`: consumed by `task-sweep-gmail`, not here
- `calendar_title`: event summary
- `drive_title`: file title
- `slack_channel`: Slack channel name a mention/message came from (e.g. `#random`)
- `slack_dm`: Slack sender of a DM (display name or user ID)
- `clickup_name`: retained for schema compatibility; unused now that ClickUp isn't a source
- `bullet_text`: extracted item description (backstop only)
- `any`: every layer, every field

An item is blacklisted if ANY applicable entry matches. Entries are OR'd.

### Layer 1: subagent prompt injection

Append a "Skip the following" block to each per-source subagent prompt, listing every
entry whose scope applies to that source (plus `any` entries), one bullet per rule.

### Layer 2: post-extraction backstop

After combining subagent outputs, filter every candidate: `bullet_text` and `any`
patterns against `description`; source-scope patterns against the `source` field. Drop
matches; count as `blacklisted` for the audit log.

## Step 1: Query connectors in parallel

Issue all queries in a SINGLE message with multiple tool calls.

### Google Calendar

Tool: `mcp__34c7f534-9bc8-4c46-addd-137d1d5b9246__list_events`

Window: `{N} days ago 00:00:00` to `today 23:59:59`, local time. PageSize 100.

### Google Drive (meeting notes)

Tool: `mcp__9fb8d0bd-8685-4d84-a0f3-2791e8831f31__search_files`

Query: `modifiedTime > '{ISO_DATE}T00:00:00Z' and (title contains 'notes' or title contains 'meeting' or title contains '1:1' or title contains 'sync')`. PageSize 30.

### Slack (mentions + DMs)

Tool: `slack_search_public_and_private` (resolve the session prefix at runtime).

Two searches, both with `sort: "timestamp"`, `sort_dir: "desc"`, `after` set to the
window-start Unix timestamp, `response_format: "detailed"` (needed for the `Permalink:`
and `Message_ts:` fields extraction reads), and `include_context: false` (the context
messages default on and bloat the response for no benefit here). Each call returns at
most 20 results; paginate with the returned cursor if the window overflows.

1. Mentions: `query: "<@U055SAT6ZNY>"` with `channel_types: "public_channel,private_channel,mpim"`.
   This catches every channel message that @-mentions Andy.
2. DMs: `query: "to:me"` with `channel_types: "im"`. This catches direct messages
   addressed to Andy.

`after` takes a plain Unix timestamp (seconds, no decimal); the window-start epoch works
directly. Each detailed result carries `Channel ... (ID: C...)`, `From ... (ID: U...)`,
`Message_ts:` (the real decimal-epoch `ts`), and `Permalink:`. Extraction uses the
channel ID + `Message_ts` for `slack_read_thread` and the permalink for the task body.

Exclude messages Andy himself sent (the search may surface his own messages in DM
threads); filter `from:` Andy out in extraction. When a hit is a threaded reply and the
ask is unclear without context, use `slack_read_thread` (channel_id + parent message_ts)
to read the surrounding thread before extracting.

### Jira (opt-in only)

Only if the user explicitly asks ("include Jira this time"): `mcp__f1ff5246-dfff-4406-9320-325ead4a7b66__searchJiraIssuesUsingJql` with `(assignee = currentUser() OR reporter = currentUser()) AND updated >= -{N}d AND statusCategory != Done ORDER BY updated DESC`.

Do NOT query Gmail (task-sweep-gmail owns it) or ClickUp (never a source).

## Step 2: Handle oversized responses with subagents

Slack searches are capped at 20 results per call and rarely overflow; paginate with the
returned cursor instead of saving to disk. Calendar and Drive are the usual overflow
sources. When any tool returns "result exceeds maximum allowed tokens. Output has been
saved to /var/folders/...", spawn a general-purpose subagent per saved file:

```
Read this saved {Calendar|Drive|Slack} tool output: {SAVED_PATH}

It is JSON with schema {events|files|messages: [{...}]}. Probe first with jq to learn the actual shape, then read fully.

The user is andy@portlandleathergoods.com, CEO/owner of Portland Leather Goods. Identify EVERY discrete outstanding action item, follow-up, ask, or commitment that involves Andy from the last {N} days. Be liberal: if it sounds like an open loop, include it.

For Slack specifically: only extract items where someone is asking Andy for something or
where he owes a reply/action. Ignore messages he merely was mentioned in for visibility
(FYI cc's, channel-wide @here/@channel with no ask of him). Ignore his own sent messages.

For each item, extract:
- A concise plain-English description, written as Andy would type into an inbox (terse, action-oriented)
- Source identifier ({meeting title, file title, Slack channel name or DM sender})
- Source date (YYYY-MM-DD of the meeting/edit/message)
- An inferred project from this list: legal, vendor-ops, product, marketing, ops, hr, exec-team, finance, security, ceo-comms

Return strict JSON only, no prose:
[{"description": "...", "source": "...", "source_date": "...", "inferred_project": "..."}, ...]

Skip pure automated/notification items.

ADDITIONAL SKIP RULES (from user's blacklist):
{BLACKLIST_RULES_FOR_THIS_SOURCE}
```

Substitute `{BLACKLIST_RULES_FOR_THIS_SOURCE}` with applicable entries as bullets, or `(none)`. Spawn subagents in parallel.

## Step 3: Combine and dedupe

### Pass 1: cross-source dedupe

Two items match if normalized descriptions overlap significantly (lowercase, strip
stopwords, bigram overlap >= 60%). Keep the more specific source (Drive meeting note
beats generic calendar entry). Items created by a task-only Gmail run this session are
already in ClickUp and fall to Pass 2.

### Pass 2: dedupe against ClickUp

Compare each survivor against the corpus from pre-flight (open task names, recently
completed task names, queued captures, plus any tasks task-sweep-gmail created this
session). Same fuzzy match. Matched → drop; it's already tracked. This is the
load-bearing dedupe: re-running tomorrow must NOT re-add items still sitting in INBOX
or clarified into active tasks.

### Pass 3: blacklist backstop

Apply the built-in ignores (see "Built-in ignores" above) and the user-blacklist
backstop filter. Count drops separately from dedupe. Frequent hits here mean the prompt
injection isn't sticking and the pattern may need tightening.

## Step 4: Create INBOX tasks

For each surviving item, `clickup_create_task`:

- `list_id`: `901103548796`
- `name`: the description, verbatim
- `status`: `inbox` (lowercase, matching the workspace's actual status name)
- `assignees`: `["75395581"]` (Andy). New tasks are always unassigned, so the SPEC.md
  assign-if-unassigned rule sets him here at creation.
- `description`:

  ```
  Source: <source> (<calendar|drive|slack>)
  Source date: <source_date>
  Project hint: <inferred_project>
  ```

  For Slack items, append a `Permalink: <message permalink>` line when the search result
  carries one, so triage can jump back to the message.

ClickUp creation dates cannot be backdated, so `Source date:` is what the briefing's
aging logic reads. `Project hint:` is what task-clarify's Q2 reads.

Create tasks in parallel batches. If a creation fails after one retry, append that item
to `.clickup-queue.md` in the queue format defined in task-capture, using the item's
source date as the line timestamp and the project hint in trailing brackets:

```
- [ ] <source_date> 00:00 — <description> [<inferred_project>]
```

Count it as `queued`. A later flush reconstructs the `Source date:` and `Project hint:`
lines from this, so nothing is lost in the round-trip.

## Step 5: Log the sweep

Append to `.sweep.log`:

```
<ISO datetime> | window=<N>d | candidates=<X> | deduped=<Y> | blacklisted=<B> | created=<Z> | queued=<Q> | gmail=<covered|delegated|skipped>
```

`blacklisted` counts Pass 3 drops only. Empty blacklist → `blacklisted=0`. `gmail` is
`covered` (state was fresh), `delegated` (task-only run invoked), or `skipped` (state
unreadable and the user declined a delegated run).

This line is also the last-sweep marker the next run reads in Pre-flight Step 1. It is
written on every completed run, including runs that created zero tasks, so the marker
always advances. The leading `<ISO datetime>` must be the run's actual time in
parseable ISO 8601, since Pre-flight parses it directly. If the run fell back to 14
days because the prior line was unparseable, also append
` | state_error=unparseable_last_line`.

## Step 6: Report to user

One paragraph, terse:

```
Swept since the last sweep ({N}d). Pulled {X} raw signals from Calendar/Drive/Slack; Gmail {covered by the 8:30 run | gap covered, {G} tasks}.
After dedupe: {Z} new inbox tasks created, {Y} dropped as already tracked, {B} dropped by blacklist.
New items span {project_list}. Run "my briefing" or "clarify my inbox" to triage.
```

Omit the blacklist clause if `B == 0` and the blacklist file is empty; if entries
exist, report `0 dropped by blacklist` so the user knows it ran. Mention `queued` only
if nonzero. Don't list items individually.

When the window was user-specified, open with `Swept the last {N} days.` instead. On
the first-run 14-day fallback, say `No prior sweep on record, swept the last 14 days.`

## Behavior rules

- Query all three default sources (Calendar, Drive, Slack). If one fails or is
  unauthenticated, note it in the report and proceed with the rest. Jira is opt-in.
  Gmail only via task-sweep-gmail. ClickUp is never a source.
- The user is highly technical. Skip preamble. Don't explain dedupe.
- Never use em-dashes in prose.
- Zero new items: "Sweep complete. No new items after dedupe." Don't pad.
- Subagent returns invalid JSON: retry once with a stricter prompt ("output ONLY a JSON
  array"). Fails again → drop that source, continue, note it.
- Blacklist YAML fails to parse: log `blacklist_error=<message>` to `.sweep.log`,
  proceed with empty blacklist, mention it in the report.

## Project taxonomy (hints only)

`legal`, `vendor-ops`, `product`, `marketing`, `ops`, `hr`, `exec-team`, `finance`,
`security`, `ceo-comms`. These are capture-time hints; the real project assignment
happens at clarify time when the task moves to a Technology folder. No fit → omit the
`Project hint:` line.

## Edge cases

- Connector access revoked mid-sweep: report which failed, continue with the rest.
- Slack mention with no actual ask (Andy @-mentioned for visibility, or an @channel that
  swept him up): drop it. A bare mention is not an action item. Only emit a task when
  someone wants something from him or he owes a reply.
- Slack DM that is pure chatter (social, already-resolved back-and-forth): drop. Apply
  the same "is there an open loop for Andy" test used for meeting notes.
- Slack thread where the ask is buried: pull the parent via `slack_read_thread` for
  context before deciding. Still emit at most one item per distinct ask.
- Slack search returns Andy's own messages: filter them out (`from:` Andy). He doesn't
  owe himself anything.
- Slack bot/app DMs (e.g. the Google Drive bot, GitHub, alerting apps): the `to:me` DM
  search surfaces these. Drop any result whose sender is a bot/app or has an empty text
  body. These are P3-style automation, never an ask. Keep `include_bots` at its default
  (false), but still backstop on the sender being a real human.
- Slack unauthenticated or the connector is absent: note "Slack not connected" in the
  report and proceed with Calendar/Drive. Do not block the sweep.
- Opaque calendar title ("Sync", "Catch-up") with no description: infer from attendees
  if visible; otherwise emit "follow up on <title> from <date>" and let triage sort it.
- Meeting note with zero captured next-steps: still emit one item: "follow up on open
  items from <meeting title> <date>".
- Very short window (1-2 days) producing a flood: don't truncate. The user asked for it.
- Over-broad blacklist (Pass 3 drops > 25% of candidates): flag in the report:
  "blacklist dropped {B}/{X} candidates this run, may be over-broad". Don't refuse to run.
- Personal List missing the `inbox` status: stop before creating anything, point to
  MIGRATION.md.
- Dedupe open pass returns `count: 0`: do NOT trust it. Almost always a status-string
  mismatch (uppercase vs the workspace's lowercase). Re-run without the `statuses`
  filter, same scope, and use that. Only treat the corpus as truly empty if the
  unfiltered query also returns zero.
- `.sweep.log` present but last line unparseable: fall back to 14 days for this run,
  log `state_error=unparseable_last_line` on the new line, proceed.
- Last sweep timestamp in the future (clock skew or hand-edited log): treat as 0
  elapsed, clamp the window to a 1-day minimum so the run still pulls same-day activity.
- Long gap since last sweep (e.g. 40 days): do not cap. Incremental is uncapped by
  design. Expect more candidates; dedupe handles the rest.
- `.gmail-triage-state.json` unreadable: offer the delegated task-only Gmail run anyway
  (it self-heals its own state); if declined, log `gmail=skipped` and note in the
  report that Gmail was not covered.
