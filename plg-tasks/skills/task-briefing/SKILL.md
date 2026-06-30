---
name: task-briefing
description: >
  Run the interactive morning task briefing over Andy's ClickUp task system (Personal List
  901103548796 plus the project, workflow, and Inbox lists inside the Technology space's
  Area folders). Use this skill when the scheduled 9 AM trigger fires, or when the user
  asks for "the briefing", "morning briefing", "my tasks today", "run my briefing", "what's
  on my plate", "what should I work on today", or "daily standup". The briefing walks
  yesterday's wins, overdue, due-this-week, blocked, inbox triage (with escalation), the
  dual system check (legacy name: meatball check), today's focus picks, and open
  clarifications. Interactive: the user answers inline and tasks get updated as the
  conversation progresses.
---

# Task Briefing Skill

Run the daily interactive task briefing. The briefing is a conversation, not a report.
Walk the user through each section in order, asking decisions as you go, and updating
ClickUp as the user answers.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List (inbox): `901103548796`
- Technology space (Area folders): `90114184448`
- Sweep audit log: `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep.log`
- Gmail coverage marker: `/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-triage-state.json` (written by `task-sweep-gmail`)
- Fallback queue: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-queue.md`
- Config file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml` (holds `archive_list_id` for the drop-at-triage action, `andy_user_id` for assignment)
- Andy's ClickUp user ID: `75395581` (`andy_user_id`; SPEC.md Assignment rule)
- System registry: `/Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml` (schema 3)

## Task location display

Tasks live two levels deep. Everywhere a section names a task's home, render
"<Area> / <project>" (e.g., "Platform Admin / NetSuite sync"), "<Area> / Inbox" for Area
Inbox tasks, or "Personal List". Resolve list ids to names via the registry; fall back to
the hierarchy for unregistered lists (and let system-maker's drift onboarding handle
them on next touch).

## Pre-flight

Gather the data before talking. Batch independent calls in one message.

1. Gmail coverage check. Read `last_run_iso` from `.gmail-triage-state.json`. If the
   scheduled 8:30am `task-sweep-gmail` run has not happened today (marker older than
   today 8:30, or file missing), invoke `task-sweep-gmail` in task-only mode now so
   fresh email tasks land before inbox triage. One line to the user: "Covering this
   morning's Gmail first." Skip silently when covered.
2. `clickup_filter_tasks` over the task universe (`list_ids: ["901103548796"]` and
   `space_ids: ["90114184448"]` in two calls), `statuses: ["inbox", "active", "blocked",
   "someday"]`. Lowercase per the SPEC.md status convention: the filter matches
   case-sensitively against the workspace's lowercase names; uppercase silently returns
   zero. Filter by explicit statuses, not `include_closed: false`: DONE is a Done-group
   status and would otherwise leak into the open set. Zero-count guard per SPEC.md.
   Exclude tasks in lists under the Project Archive folder (`infrastructure: true` in
   the registry) and in folderless lists other than Personal List's own space.
3. `clickup_filter_tasks` with `include_closed: true`, `date_done_from: <yesterday>` for
   the wins section.
4. For INBOX tasks (triage) and BLOCKED/ACTIVE tasks where you'll need staleness or
   descriptions: `clickup_get_task` each, in parallel. Inbox aging: use the `Source date:`
   description line when present, else the task's creation date. Staleness: the "Last
   reviewed" custom field.
5. If `.clickup-queue.md` has unflushed lines, flush them into INBOX tasks now (same rules
   as task-capture Step 3) and fold them into triage.
6. Load the registry for Area/project name resolution and the system check. Schema != 3:
   pause; if it's the schema 2 shape (key `meatballs:`), the v3 rebrand hasn't run, so
   offer system-maker's in-place registry migration; otherwise point to the v2 migration
   runbook. Either way, brief without the system check.
7. Compute today's date and reference points (yesterday, 7 days ago, 8 days ago, 14 days ago).

If filter calls show statuses outside the canonical set (a list missing the custom
statuses), pause and tell the user which list needs setup before the briefing can cover
it. Brief over the rest.

## Briefing structure

Deliver each section as a short block, then pause for input where indicated. Never dump
the whole briefing at once.

### Opening

Short. "Good morning. Here's where things stand for <weekday, date>."

### 1. Yesterday's wins

Tasks with DONE status completed yesterday (from pre-flight step 2). If any, short
bulleted recap, no questions. If none, skip the section entirely (don't say "no wins").

### 2. Overdue

Open tasks (ACTIVE or BLOCKED) with due date < today. For each: title, Area / project,
days overdue, next action (from description). Ask: "Are any of these still real? For each
I can: bump the due date, mark done, block, snooze, or archive." Apply answers immediately
via the task-update skill's rules. If none, skip.

### 3. Due today / this week

ACTIVE tasks due within today + 7 days, sorted by due date. Informational; feeds section 6.

### 4. Blocked

BLOCKED tasks: title, what they're waiting on (from `## Waiting on`), days since "Last
reviewed". For any blocked 14+ days, flag: "this has been waiting <N> days, chase the
blocker or snooze it?" Fresh blocks (< 7 days) are informational only.

### 5. Inbox triage

INBOX tasks in Personal List, aged per pre-flight rule.

**Escalation rules:**

- **0 to 2 days old:** skip (too fresh). Mention count only: "3 fresh inbox items, will
  surface tomorrow."
- **3 to 7 days old:** triage. For each, ask: "Clarify into a task? Drop? Snooze to
  someday?" One at a time. Clarify → hand off to `task-clarify` for that task. Drop →
  move to Archive list with comment `dropped at triage`.
- **8+ days old:** auto-snooze. Set status SOMEDAY, priority low, comment `auto-snoozed
  from inbox after 8+ days`. Apply the SPEC.md assign-if-unassigned rule on the same
  `clickup_update_task`: the task's assignees are already in the pre-flight universe
  fetch, so if that set is empty, add Andy (`assignees: ["75395581"]`); leave any existing
  assignee alone. Then tell the user: "Auto-snoozed N items that had been sitting 8+ days.
  Reverse any you want active."

The 3-7 day tier is where the friction is. Be efficient: one task at a time, short
questions.

### 5b. System check (dual)

Two counters, each offered at most once per briefing, declines not recorded:

- **Tier 1, Personal List orphans:** count Personal List tasks with status ACTIVE or
  SOMEDAY, excluding tasks covered by a suppressed `declined` entry in the registry. Net
  count >= 5: one line: "<N> personal tasks might cluster into new systems or projects.
  Run a system review?" Accepted: hand off to `system-maker` batch tier 1.
- **Tier 2, Area Inboxes:** for each Area, count ACTIVE/SOMEDAY tasks in its
  `inbox_list_id` (from the pre-flight universe fetch; no extra calls). Any Area at >= 5:
  one line: "<Area>'s inbox has <N> unfiled tasks. Carve out projects?" Accepted: hand off
  to `system-maker` batch tier 2 for that Area. Multiple Areas qualify: name them all in
  the one line; run reviews for whichever the user picks.

### 6. Today's focus

Propose 3 tasks for today. Selection rules:

- Overdue task just confirmed as still real → automatic include.
- Urgent (P0) ACTIVE task due in the next 7 days → next priority.
- High (P1) ACTIVE task due today or tomorrow → next priority.
- Fill remaining slots with high/normal ACTIVE tasks weighted by due-date proximity and
  oldest "Last reviewed".
- Exclude BLOCKED, SOMEDAY, DONE, INBOX.

Numbered list, one-line rationale per pick, each shown with its Area / project. Ask:
"Sound right, or swap any out?" On confirm: comment `picked as today's focus` on each and
set "Last reviewed" to today.

### 7. Open clarifications

ACTIVE (not BLOCKED) tasks whose description has a non-empty `## Waiting on` section:
open questions without formal blocked status. For each, ask the question. Answer now →
comment with the answer, remove the item from `## Waiting on`. Can't answer → ask whether
to flip to BLOCKED or leave active.

### Closing

Short: "Briefing complete. <N> tasks updated, <M> inbox items triaged, today's focus
locked."

Then check `.sweep.log` for the last sweep entry. Older than 7 days: "Last connector
sweep was <N> days ago. Want me to run a fresh sweep?" No log at all: "Inbox has never
been seeded from connectors. Want me to run the initial sweep?" Single offer; hand off to
`task-sweep-connectors` if accepted.

## Behavior rules

- One question at a time. Walk sections sequentially.
- Be terse. The user is highly technical and dislikes embellishment.
- Update ClickUp as decisions happen, not at the end.
- Never use em-dashes in prose.
- Say "system", never "meatball", even when the user says the old word.
- Invoked outside 9 AM ("run my briefing"): run identically. No "lite" version.
- Keep `clickup_get_task` fan-out sane: parallel calls, and only for tasks a section
  actually needs detail on.

## Edge cases

- Empty system (no open tasks): "No tracked tasks. <N> inbox items waiting." If inbox
  empty too: "Nothing to brief on. Capture some tasks first."
- User aborts midway: stop. No summary, no further updates.
- Briefing run twice in one day: run again. Focus comments append twice, fine. Auto-snooze
  only fires on 8+ day items, so it won't double-fire.
- ClickUp unreachable: retry once; if still down, say so and stop. There is no offline
  briefing.
- Tasks found in archived project lists (not yet dragged to Project Archive): exclude
  from every section; mention once if any are open ("<N> open tasks sit in archived
  project '<name>', want them migrated?").
