---
name: task-sweep-gmail
description: >
  Gmail arm of Andy's task sweep system. Scan new Gmail mail (read, unread, and archived)
  since the last sweep, classify each thread internally (P1-P4 decision logic, no Gmail
  labels), create raw INBOX tasks in ClickUp Personal List (901103548796) for real asks,
  and mark clear unread marketing noise as read. Use this skill when the user says
  "triage my inbox", "run inbox triage", "check my email", "process my inbox", "what's
  important in my inbox", "sweep my gmail", "run the email agent", when the scheduled runs
  fire (8:30am / 1pm weekdays), or when task-sweep-connectors or task-briefing invokes it
  to cover a Gmail gap (task-only mode). Learns Andy's preferences over time from a
  preferences file. Does NOT apply Gmail labels, draft replies, write digests, archive,
  trash, or send anything. Formerly the standalone gmail-triage skill (deprecated 2026-06).
---

# Task Sweep Gmail

The Gmail-specialized capture connector of the plg-tasks sweep system. Owns Gmail
exclusively: task-sweep-connectors no longer scans Gmail. Two jobs:

1. Route real asks into ClickUp as raw INBOX tasks (ownership of the action item
   transfers to ClickUp at capture; Gmail keeps nothing).
2. Inbox hygiene: mark clear unread marketing/automated noise as read.

It never applies Gmail labels, never drafts replies, never writes digests, never
archives, trashes, or sends. Tier classification (P1-P4) survives only as internal
decision logic.

Read SPEC.md at the plugin root for system-wide terminology and shared conventions.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Gmail tools: resolve at runtime (prefix is session-specific); logical names
  `search_threads`, `get_thread`, `unlabel_message`, `unlabel_thread`.
- Personal List (destination): `901103548796`
- Technology space (dedupe scope): `90114184448`
- Andy's ClickUp user ID: `75395581` (`andy_user_id` in `.clickup-config.yaml`; SPEC.md Assignment rule)
- Preferences (read + update): `/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-preferences.md`
- State (read + update): `/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-triage-state.json`
- Sweep blacklist (read): `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep-blacklist.yaml`
- Fallback queue: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-queue.md`

## Modes

- **Full** (default; user-invoked or scheduled): classify, create tasks, mark unread
  noise read, update preferences and state.
- **Task-only** (invoked by task-sweep-connectors gap-check or task-briefing
  pre-flight): classify and create tasks only. No mark-read, no preferences update.
  State still updates (`last_run_iso`, thread records) so dedupe holds.

## Internal tiers (classification only, never Gmail labels)

| Tier | Meaning | Action |
|------|---------|--------|
| P1 | Direct, work-related request made of Andy | Create ClickUp INBOX task |
| P2 | Real, human, not urgent (FYIs, cc's, routine back-and-forth) | Create ClickUp INBOX task unless `p2_to_tasks: false` in prefs |
| P3 | Automated but legitimate (receipts, alerts, reports) | Nothing |
| P4 | Marketing, newsletters, cold outreach | Mark read if still unread (full mode only) |

The single strongest P1 signal is a direct, work-related request made of Andy,
regardless of sender. When unsure between noise and legitimate, classify P2 (surface as
a task candidate), never P4. A missed real email costs more than one extra inbox task.

## Decision order (first match wins)

1. VIP never-bury list (from prefs): never P4, worst case P2.
2. Direct address + a real ask of Andy → P1.
3. Known human correspondent (prior threads/sent mail) → P2, or P1 if it contains a
   direct ask.
4. Automated-but-legitimate → P3.
5. Bulk/marketing markers (`list-unsubscribe`, visible unsubscribe link, no-reply or
   `marketing@`/`news@`-style sender, templated HTML) → P4.
6. Cold outreach (first contact, generic personalization) → P4; if it looks like a real
   prospect, P2 instead so it surfaces as a task.
7. Tie / genuinely unsure → P2.

## Built-in ignores (always skip)

Plugin-level skip patterns that ship with the skill and apply on every run, before and
independent of the user's `.sweep-blacklist.yaml`. They exist for automated notification
mail that is never an action item for Andy. Treat a built-in match exactly like a
blacklist match: the thread never becomes a task. Built-in hits count toward the same
`blacklisted` total in the report (do not invent a separate counter).

Match against the subject, case-insensitive:

- Privacy Request notifications from TrueVault Polaris. Patterns (regex, `re.IGNORECASE`):
  - `/^\[TrueVault Polaris\]/` (e.g. "[TrueVault Polaris] New Privacy Request")
  - `/(CCPA|privacy)\b.*request\b.*added to polaris/` (e.g. "CCPA Email Request Added to Polaris")

Scoped deliberately to the TrueVault Polaris notification signatures, not to the phrase
"privacy request" generally, so a real human email asking Andy to act on a privacy
request still surfaces as a task.

## The run

### Pre-flight

1. Confirm the Gmail connector. Missing: stop, tell the user to connect Gmail.
2. Load `.gmail-preferences.md` and `.gmail-triage-state.json`. First run: seed
   preferences from `references/preferences-template.md`, then populate from real
   history (scan sent mail for human correspondents; scan recent inbox for
   list-unsubscribe bulk senders).
3. Window: incremental from `last_run_iso` in state. First run (no state): 14 days.
   Missed scheduled runs self-heal: a late run covers the whole gap automatically.
4. Load the blacklist (scopes `gmail_subject`, `gmail_sender`, `any`). Missing or
   empty: proceed silently. Match semantics per task-sweep-connectors.
5. Build the ClickUp dedupe corpus per the shared convention in SPEC.md: lowercase
   statuses (`["inbox", "active", "blocked", "someday"]`), zero-count guard, plus a
   recently-closed pass with `date_done_from: <window start>`. Reuse a corpus already
   fetched this session (e.g. when invoked mid-sweep by task-sweep-connectors).
6. Flush any unflushed `.clickup-queue.md` lines per task-capture Step 3 rules.

### Fetch

Query: `after:<last_run_date> -in:sent -in:draft -in:trash -in:spam`. Covers everything
new since the last sweep regardless of read state or location: unread inbox mail, mail
Andy has already opened, and mail he has archived out of the inbox. Excludes Sent,
Drafts, Trash, and Spam. State (`threads` map) is the dedupe guard against re-triaging
mail seen on a prior run, not the read/archive state of the mail itself. Cap:
`backlog_cap` threads (default 100), most recent first; report any remainder.

### Classify and dedupe

For each thread, apply the decision order. Skip threads already present in state
(`threads` map): never re-triage. Then for P1/P2 candidates:

- Built-in ignore check (see "Built-in ignores" above) against the subject. Matches
  drop, counted as blacklisted. Runs regardless of whether a user blacklist exists.
- Blacklist check (`gmail_subject` against subject, `gmail_sender` against from,
  `any` against both). Matches drop, counted as blacklisted.
- Fuzzy dedupe against the ClickUp corpus (shared convention: normalize, bigram
  overlap >= 60%). Matches drop; the ask is already tracked.

### Create tasks

One task per email. `clickup_create_task`:

- `list_id`: `901103548796`
- `name`: a terse, action-oriented one-liner of the ask, as Andy would type it
- `status`: `inbox` (lowercase; see SPEC.md status convention)
- `assignees`: `["75395581"]` (Andy). New tasks are unassigned, so the SPEC.md
  assign-if-unassigned rule sets him at creation.
- `description`:

  ```
  Source: <thread subject> (gmail)
  Source date: <YYYY-MM-DD of the email>
  Tier: <P1|P2>
  Thread: <gmail thread link>
  Project hint: <slug, only when inferable from the standard taxonomy>
  ```

No ClickUp priority at capture: capture raw, clarify later. The `Tier:` line is signal
for task-clarify, not a priority. Record `task_created: true` against the thread ID in
state before moving on; a thread with `task_created: true` never creates a second task.

Creation fails after one retry: append to `.clickup-queue.md` in the task-capture queue
format with the email date as the timestamp, count as queued.

### Mark noise read (full mode only)

P4 threads that are still unread: remove `UNREAD` via `unlabel_thread`. Skip P4 threads
that are already read or archived: there is nothing to mark, so leave them untouched.
Never a VIP sender. Mixed Inbox/Trash threads can fail with "Requested entity was not
found": fall back to `unlabel_message` on the specific inbox message ID.

### Update state and learning

Update `.gmail-triage-state.json`: `last_run_iso` to now, one record per triaged
thread (tier, timestamp, `task_created`). Prune records older than 60 days.

Full mode only, update `.gmail-preferences.md`:
- Explicit (primary): corrections Andy gives in chat ("that newsletter isn't a task",
  "anything from Flexport about shipments is P1") become sender rules, domain rules,
  or correction-log entries.
- Behavioral (secondary, light): obvious signals only (he archived something this
  skill surfaced repeatedly → that sender trends lower). Never over-fit on one signal.

### Report

One terse paragraph: threads scanned, tasks created (with names if <= 5), noise marked
read, queued/blacklisted counts only if nonzero. Task-only mode: prefix with "Gmail
gap covered:". Zero everything: "Gmail sweep complete. Nothing new." Don't pad.

## Schedule

Weekday runs at 8:30am (seeds ClickUp before the 9am briefing) and 1pm. Cron
`30 8 * * 1-5` and `0 13 * * 1-5`, prompt "run task-sweep-gmail". If the app was closed
at fire time the scheduler runs it at next launch; independently, the incremental
window means any run covers all missed time, and task-briefing's pre-flight invokes
task-only mode when the morning run hasn't happened.

## Never

- Never apply or create Gmail labels (the v3-era P1-P4 labels are abandoned; Andy can
  delete them in Gmail at leisure).
- Never archive, trash, or send. Never draft replies. Never write digests.
- Never touch Sent, Drafts, Trash, or Spam.
- Never re-mark or re-touch mail that is already read or archived: read it for task
  capture, but make no write to it.
- Never mark a VIP sender's mail as read.
- Never set ClickUp priority at capture.
- Never create a second task for a thread already in state with `task_created: true`.

## Edge cases

- Vault not mounted: stop. State and preferences are load-bearing; running without
  them re-triages and duplicates.
- ClickUp unreachable: classify anyway, queue every task candidate to
  `.clickup-queue.md`, still mark unread noise read (full mode), update state. Report
  queued count.
- State file corrupt/unparseable: fall back to a 3-day window, rebuild state fresh,
  note it in the report. Dedupe against ClickUp still protects against duplicates.
  Note: with read/archived mail now in scope, a state rebuild can surface
  already-handled mail as fresh candidates; ClickUp dedupe is the backstop.
- More than backlog_cap threads: triage the cap, report the backlog; next run picks
  up the rest via the window filter.
