---
name: task-clarify
description: >
  Triage a raw INBOX task in Andy's ClickUp "Personal List" (list id 901103548796) into a
  fully specified task, assigned two-level: an Area (system folder in the Technology
  space; legacy term: meatball) and within it a project list or the Area's Inbox list;
  tasks fitting no Area stay in Personal List. Use this skill when the user wants to
  clarify an inbox item, when the morning briefing reaches inbox triage and the user
  chooses "clarify", or when the user says "clarify this task", "let's sharpen X", "turn
  this inbox item into a real task", or any similar variant. Runs a trimmed interview
  (5-8 questions max) by default; user can opt into a full process-interviewer for
  complex items.
---

# Task Clarify Skill

Convert an INBOX task into a fully specified one: fields set, description written, moved
to its destination. Destination is three-way: a project list inside an Area, the Area's
Inbox list (fits the Area, no project), or Personal List (fits no Area). Run a short
focused interview, then apply.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List (inbox): `901103548796`
- Technology space (Area folders): `90114184448`
- Config file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml` (holds `andy_user_id`)
- Andy's ClickUp user ID: `75395581` (canonical value of `andy_user_id`; read config at runtime, fall back to this)
- System registry: `/Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml` (schema 3)

## Pre-flight

1. Identify the target task. If the user named it, find it via `clickup_search` or by
   filtering Personal List for INBOX status (`clickup_filter_tasks`,
   `list_ids: ["901103548796"]`, `statuses: ["inbox"]`, lowercase per the SPEC.md status
   convention). If ambiguous, list matches and ask.
2. `clickup_get_task` on it: you need the description (sweep metadata lines) and creation date.
3. Load the registry. Schema != 3: stop; if it's the schema 2 shape (key `meatballs:`),
   offer system-maker's in-place registry migration, otherwise point to the v2 migration
   runbook. Cache the Area/project tree (names, scopes, list ids) for the session. The
   live hierarchy (`clickup_get_workspace_hierarchy`) is fetched at most once per session
   and shared with system-maker (SPEC.md hierarchy cache). If it shows folders or lists
   with no registry entry, system-maker's drift onboarding applies before the clarify
   proceeds.

## Trimmed interview (default)

Focused questions, one at a time, always recommend an answer, accept short replies
("yes", "use that").

### Q1: Title

Recommend a concise title derived from the task name. "I'd title this 'Q3 vendor
renewal'. Use that, or rename it?"

### Q2: Area, then project (two-level)

**Level 1, Area.** Check the description for a `Project hint: <slug>` line (stamped by
task-sweep-connectors or task-sweep-gmail); hints are Area-level. Map the hint to the closest Area by scope
sentence and recommend it. No hint: recommend the most plausible Area from registry
scopes, or "stays personal" if nothing fits. Fit-match against Area scope sentences, not
names. No Area fits without semantic stretching → invoke `system-maker` inline mode
(Area branch): it applies the strict Area bar and either proposes a new Area in one
exchange or returns "stays personal". If the task stays personal, skip level 2.

**Level 2, project.** Within the matched Area, fit-match against project scope
sentences. A project fits → recommend it. None fits → recommend the Area's Inbox list as
the default, and let system-maker's inline mode (project branch) decide whether a new
project proposal is warranted (substance test). If the user names a project that doesn't
exist, treat it as an accepted project proposal and hand creation to system-maker so
the registry stays consistent. Never create folders or lists directly from this skill.

Archived Areas and projects are never destinations.

### Q3: Priority

Recommend `normal` (P2) by default; `high` if the text has urgency signals ("urgent",
"asap", "by Friday") or the description carries `Tier: P1` (stamped by task-sweep-gmail:
a direct work request made of Andy). Map: P0=urgent, P1=high, P2=normal, P3=low. Email
tiers are signal, not a mapping; recommend, don't auto-set.

### Q4: Due date

Recommend based on signals in the text ("by Friday" → next Friday, "Q3" → end of Q3,
otherwise none). "Due date? I'm reading <signal> as <date>, or none."

### Q5: Next action

The most important field. Ask: "What's the concrete next physical action? Not 'figure it
out'. What would you do first if you sat down with this right now?"

Push back if vague. A good next action is something a stranger could execute: "Email
Maria asking for current contract terms", not "look into the contract".

If the user can't articulate one in two tries, offer: "This might be too fuzzy for a
quick clarify. Want me to run the full process-interviewer on it?"

**Enforcement gate (hard stop).** Next action is the one required field that hard-blocks
graduation. If it is still empty after the interview, do not set status ACTIVE. Say:
"Can't graduate this without a next action; leaving it INBOX." Leave the task as INBOX
and stop. Every other required field warns but proceeds (see Applying the result).

## Full interview (opt-in)

If the user says "full interview", or the trimmed interview reveals genuine complexity
(multi-step dependencies, unclear scope), invoke the `process-interviewer` skill with the
task as context. Use the resulting plan to populate the description; attach the full plan
as a comment if it's long.

## Required-field check before applying

This skill is the enforcement gate for the required-field standard (authoritative in
SPEC.md; audited later by task-validate). Before writing, confirm the graduated task will
satisfy it:

| Field | Rule | On failure |
|---|---|---|
| Next action | `## Next action` non-empty | **Hard stop.** Do not set ACTIVE; leave INBOX (see Q5). |
| Title | Non-empty | Warn, proceed. |
| Priority | Set | Warn, proceed (recommend normal if the user skipped Q3). |
| Area assignment | Filed to an Area list or intentionally Personal List | Warn, proceed. |
| Last reviewed | Field set to today | Warn, proceed (already skip-and-warn if the field is missing on the list). |
| Due date | Required **only** when priority is urgent/high | Warn, proceed. |
| Assignee | Andy is an assignee (assign-if-unassigned per SPEC.md) | Warn, proceed. |

Warnings are visible and overridable: name the gap in one line ("no due date set on a
high-priority task; proceeding anyway") and continue. Only the next-action gate blocks.

## Applying the result

Once the interview is done, in this order:

1. `clickup_update_task`:
   - `name`: confirmed title
   - `status`: `ACTIVE`
   - `priority`: mapped value
   - `due_date`: if set
   - `markdown_description`: the standard template below. Preserve any `Source:` /
     `Source date:` / `Thread:` metadata lines from the sweep at the top. Drop the
     `Project hint:` and `Tier:` lines (consumed).
   - `custom_fields`: set "Last reviewed" to today. Discover the field ID via
     `clickup_get_custom_fields` on the destination list, at most once per list per
     session (SPEC.md field-ID memoization); if missing there, skip and warn once per
     session.
   - `assignees`: apply the SPEC.md assign-if-unassigned rule. The INBOX task you fetched
     in Pre-flight already carries its assignees; if that set is empty, pass
     `["75395581"]` (Andy, from `andy_user_id`) on this update. If it already has an
     assignee, omit `assignees` so the existing one is preserved. Config unreadable: pass
     `["me"]` and warn once.

   ```markdown
   ## Why

   <one or two sentences from the interview>

   ## Next action

   <the concrete next action from Q5>
   ```

2. If a destination other than Personal List was chosen: `clickup_move_task` to the
   project list or the Area's Inbox list. Move AFTER the field updates so nothing is lost
   if the move fails.
3. `clickup_create_task_comment`: `clarified from inbox; was: "<original task name>"`
   (only if the name changed; otherwise `clarified from inbox`).

## Confirm

One line: "Clarified: '<title>' → <Area> / <project | Inbox> (or 'Personal List'),
<priority>, due <date or 'none'>."

## Behavior rules

- One question at a time. Always recommend an answer.
- Don't waffle. Five questions, done. Q2's two levels count as one question when the
  recommendation covers both ("AI platform / Cowork rollout, yes?").
- The user is highly technical. No field explanations.
- Never use em-dashes in prose.
- Say "system", never "meatball", even when the user says the old word.

## Edge cases

- Task isn't INBOX status: say so and ask whether to re-clarify anyway (allowed; log
  `re-clarified` instead of the inbox-origin comment).
- User says "actually drop this one" midway: move the task to the Archive list
  (`archive_list_id` from the config file) with a final comment `dropped at triage`. Do
  not delete.
- Multiple inbox tasks to clarify in one session: walk them in order, one interview per task.
- Status update rejected (list lacks custom statuses): stop, name the list, point to
  MIGRATION.md. Don't improvise a status.
- Move fails after update succeeded: the task is clarified but still in Personal List.
  Say so; suggest retrying the move later. Nothing is lost.
- Task fits two Areas equally: ask, one line, two options. Never guess silently.
