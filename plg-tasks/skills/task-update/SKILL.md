---
name: task-update
description: >
  Update a task in Andy's ClickUp task system (Personal List 901103548796 plus the
  project, workflow, and Inbox lists inside the Technology space's Area folders). Use
  this skill whenever the user wants to change a task's status, mark a task done, archive
  a task, bump its last-reviewed date, log progress, block or unblock it, change its
  priority, due date, or project, or add a note. Trigger on phrases like "mark X done",
  "I finished X", "I'm blocked on X", "snooze X to someday", "log progress on X",
  "archive X", "delete X", "I worked on X today", "touched X", "I reviewed X", "set X to
  P1", "change X due date", "move X to project Y", or any variant referring to an
  existing task.
---

# Task Update Skill

Modify an existing ClickUp task. Handles status changes, comments, field edits, project
moves, and archive moves.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List: `901103548796`
- Technology space (Area folders): `90114184448`
- Config file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml` (holds `archive_list_id`)
- System registry: `/Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml` (schema 3; resolves Area/project names to list ids)

## Finding the task

The user refers to tasks by partial title ("the vendor renewal one"). To find it:

1. `clickup_search` with the user's words, or `clickup_filter_tasks` over the task
   universe (`list_ids: ["901103548796"]` plus `space_ids: ["90114184448"]`).
2. If multiple matches, list them and ask which, naming each task's Area / project.
3. If zero matches, say so and offer to capture it as a new task instead.

## Common mechanics

Every operation below also does both of these unless stated otherwise:

- Set the "Last reviewed" custom field to today (`clickup_update_task` `custom_fields`;
  discover the field ID on the task's list via `clickup_get_custom_fields`, at most once
  per list per session per SPEC.md field-ID memoization; if the field doesn't exist on
  that list, skip it and warn once per session).
- Append a comment recording what happened (`clickup_create_task_comment`). Comments are
  the task's log; one comment per event, terse, no date prefix needed.

## Operations

### Mark done

1. `clickup_update_task`: `status: DONE`.
2. Comment: `completed`.
3. Confirm: "Marked done. Will show in tomorrow's wins."
4. **Daily-log hook.** Unless the task has the `no-log` tag, hand off to the `daily-log`
   skill (plg-log plugin):
   - Propose: `- HH:MM #log/shipped <task name>`; append ` (project: <Area> / <project>)`
     if the task lives in a project or workflow list.
   - Prompt: `Log this as #log/shipped? (yes / no / edit)`.
   - yes → invoke daily-log; no → nothing; edit → accept rewritten text, then invoke daily-log.
   - Opt-out, not opt-in: skip the prompt silently only when the `no-log` tag is present.
5. **Project archive hook.** If this was the last open task in a `type: project` list
   (check the pre-fetched universe or one `clickup_filter_tasks` call on that list),
   surface system-maker's archive offer in one line: "That was the last open task in
   '<Area> / <project>'. Archive the project?" Accepted → system-maker's project
   archive flow. Workflows and Inbox lists: no offer.

### Block

1. Edit the description: add or update a `## Waiting on` section listing the blocker(s).
   Use `clickup_get_task` first to read the current description, then
   `clickup_update_task` with `markdown_description` carrying the full updated text.
   Never write a partial description.
2. `status: BLOCKED`.
3. Comment: `blocked, waiting on <thing>`.

### Unblock

1. Remove the resolved item from `## Waiting on` (drop the section if empty).
2. `status: ACTIVE`.
3. Comment: `unblocked`.

### Snooze to someday

1. `status: SOMEDAY`.
2. Comment: `snoozed to someday`.

### Archive / delete

1. Comment: `archived`.
2. `clickup_move_task` to the Archive list (`archive_list_id` from config).
3. Confirm: "Archived."
4. Per standing preference, archive instead of hard-deleting. Hard delete
   (`clickup_delete_task`) is never offered; it happens only if the user explicitly
   insists after you've proposed archive, and you confirm once before doing it.

### Log progress / touch

1. If the user gave a note, comment with it; otherwise comment `reviewed, no changes`.
2. "Last reviewed" bump happens via common mechanics. Confirm: "Logged."

### Change priority / due / project

- Priority: `clickup_update_task` `priority` (P0=urgent, P1=high, P2=normal, P3=low).
  Comment: `priority → <value>`.
- Due date: `due_date` as `YYYY-MM-DD`. Comment: `due → <date>`.
- Project: resolve the destination via the registry (a project or workflow list in any
  Area, or an Area's Inbox list, possibly across Area folders), then `clickup_move_task`.
  Comment: `moved to <Area> / <project | Inbox>`. Archived projects and the Project
  Archive folder are never destinations. Moving the last open task out of a
  `type: project` list triggers the project archive hook (see Mark done step 5). For
  multi-task relocations, hand off to system-maker Mode 3 instead.

### Add a note without changing status

Comment with the user's note verbatim. Confirm: "Logged."

## Description editing rules

- Always `clickup_get_task` immediately before rewriting a description. Modify the
  retrieved text, write the whole thing back. Last-write-wins.
- Preserve the section structure: metadata lines (if any), `## Why`, `## Next action`,
  `## Waiting on`.

## Edge cases

- Task is INBOX status: redirect. "That's still in inbox. Want me to clarify it first?"
  Hand off to task-clarify if yes. Exception: archiving an INBOX task is fine (drop at
  triage).
- Marking done with a non-empty `## Waiting on`: ask "This still shows waiting on
  <items>. Mark done anyway, or are those resolved?" If resolved, clean the section as
  part of the done update.
- Status update rejected (list lacks the custom statuses): stop, name the list, point to
  MIGRATION.md.
- Config file missing when archiving: fail with a pointer to MIGRATION.md; offer SOMEDAY
  as a stopgap.
- Connector timeout: retry once, then report plainly what didn't get applied.
- Task found in a list outside the task universe (some other team's space): operate on it
  only after confirming with the user; it may have different statuses, so prefer comments
  and native fields over status changes.
- Task already in ClickUp's Closed status ("Complete", set manually in the UI): treat as
  DONE-equivalent. Don't re-set status when the user says "mark X done"; just confirm
  it's already complete and offer the daily-log hook.
- Task sits in an archived project's list (not yet dragged to Project Archive): updates
  are allowed, but flag it once: "heads up, this task is in archived project '<name>';
  migrate it to a live project?"
