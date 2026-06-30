---
name: task-stale-review
description: >
  Walk the user through their stale ClickUp tasks one at a time. A stale task is an ACTIVE
  task in Andy's task universe (Personal List 901103548796 plus the project, workflow, and
  Inbox lists inside the Technology space's Area folders) whose "Last reviewed" custom
  field is 7+ days old. Use this skill when the user says "review stale tasks", "go
  through my stale list", "clean up old tasks", "review what's been sitting", "I have too
  many stale tasks", or any similar phrase. For each stale task, offer four options:
  clarify (trimmed interview, with full process-interviewer opt-in), bump last-reviewed
  only, snooze to someday, or archive.
---

# Task Stale Review Skill

On-demand workflow that processes stale ACTIVE tasks one at a time. The user mostly
answers with a number (1-4) per task; the skill handles the ClickUp changes.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List: `901103548796`
- Technology space (Area folders): `90114184448`
- Config file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml` (holds `archive_list_id`, `andy_user_id`)
- Andy's ClickUp user ID: `75395581` (`andy_user_id`; SPEC.md Assignment rule)
- System registry: `/Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml` (schema 3; resolves list ids to Area / project names)

## Pre-flight

1. `clickup_filter_tasks` for ACTIVE tasks across the universe (`list_ids:
   ["901103548796"]` and `space_ids: ["90114184448"]`, `statuses: ["active"]`, lowercase
   per the SPEC.md status convention, zero-count guard applies). Exclude tasks in lists
   under the Project Archive folder and in archived projects' lists.
2. `clickup_get_task` on each candidate (parallel) to read the "Last reviewed" custom
   field, description, and recent context. Tasks with no "Last reviewed" value count as
   stale (treat the creation date as the review date if you need an age number).
3. Filter to (today - last reviewed) >= 7 days. Sort most-stale first.
4. Announce: "<N> stale tasks. Walking most-stale first." If zero: "No stale tasks." Stop.

## Per-task loop

### Summary block

```
<task name>  (<Area> / <project | Inbox>, or Personal List)
  priority: <priority or none>
  due: <due or "no deadline">
  last reviewed: <date> (<N> days ago)
  next action: <first line of "## Next action", or "(empty)">
  recent comments:
    <last 2 comments via clickup_get_task_comments, newest first>
```

### Options

```
1. Clarify with trimmed interview
2. Bump last-reviewed only (touched it, nothing to change)
3. Snooze to someday
4. Archive as obsolete
```

Accept variants: "1", "clarify", "interview", etc.

### Option 1: Trimmed clarify interview

Five questions, one at a time, recommendation per the process-interviewer rules. (This
differs from `task-clarify`, which is for INBOX items.)

**Q1:** Current state? Anything moved since the last comment?
**Q2:** Is the next action still right? Current: "<value>". Change it?
**Q3:** Anything blocking? Move to BLOCKED with a `## Waiting on` entry, or still genuinely active?
**Q4:** Realistic due date? Current: <due or none>. Push, pull, leave, or add?
**Q5:** Priority still right? Current: <priority>. Adjust?

For a task sitting in an Area's Inbox, append a sixth check when relevant: does it now
belong to a project in that Area? If yes, move it (`clickup_move_task`) and comment
`filed to <project> during stale review`.

If answers get tangled (multi-step dependencies, scope creep), offer: "This looks like it
needs the full process-interviewer. Switch?" Hand off if yes.

After the questions, apply via `clickup_update_task`: changed fields, rewritten
`## Next action` section (full description rewrite, read-modify-write), "Last reviewed" =
today. Also apply the SPEC.md assign-if-unassigned rule: the per-task `clickup_get_task`
from pre-flight already carries the assignees, so if that set is empty, add Andy
(`assignees: ["75395581"]`) on this same update; leave an existing assignee alone.
Comment: `stale-reviewed: <one-line summary of what changed>`.

### Option 2: Bump only

"Last reviewed" = today. Comment: `reviewed, no changes`. Confirm: "Bumped." Next task.

### Option 3: Snooze

Status SOMEDAY, "Last reviewed" = today. Comment: `snoozed to someday during stale
review`. Confirm: "Snoozed."

### Option 4: Archive

Confirm once: "Archive '<name>'? (y/n)". The only operation with a confirmation; the
others are trivially reversible.

On yes: comment `archived as obsolete during stale review`, then `clickup_move_task` to
the Archive list. Confirm: "Archived." If that was the last open task in a
`type: project` list, surface the project archive offer (task-update's hook) in one line.

## After all tasks processed

```
Stale review complete.
  Clarified: <N>
  Bumped:    <M>
  Snoozed:   <P>
  Archived:  <Q>
```

If aborted mid-run, summarize what was done and what remains.

## Behavior rules

- One task at a time, never batch.
- Recommend answers, accept short replies.
- No editorializing about why a task is stale.
- Never use em-dashes in prose.
- Read-modify-write for descriptions; fetch fresh immediately before writing.

## Edge cases

- Task looks already completed per its comments: surface it. "This looks done based on
  the comments. Mark DONE instead?" (Then the task-update done flow applies, daily-log
  hook included.)
- ACTIVE task with a populated `## Waiting on`: flag during option 1. "This has open
  waiting-on items but isn't BLOCKED. Switch to BLOCKED?"
- User archives a task with a recent progress comment: push back once. "This logged
  progress on <date>. Sure it's obsolete?"
- "Last reviewed" field missing on some list: those tasks still get reviewed (age from
  creation date), but field bumps are skipped; mention it once.
