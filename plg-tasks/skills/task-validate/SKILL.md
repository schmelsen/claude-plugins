---
name: task-validate
description: >
  Run an on-demand data-quality audit over Andy's clarified ClickUp tasks and report
  which ones are missing required fields. Scope is the task universe (Personal List
  901103548796 plus the project, workflow, and Inbox lists inside the Technology space's
  Area folders), restricted to ACTIVE / BLOCKED / SOMEDAY tasks; raw INBOX tasks are
  skipped entirely because raw is allowed to be raw. Use this skill when the user says
  "validate my tasks", "run a task validation", "audit my tasks", "check task data
  quality", "find incomplete tasks", "what tasks are missing fields", or any similar
  variant. Reports inline grouped by Area, then offers to fix flagged tasks one at a time
  by routing each through task-clarify. Read-only until the user opts into fixing. Can be
  narrowed on request ("validate the Legal area", "just check overdue tasks").
---

# Task Validate Skill

On-demand audit of clarified, filed tasks against the required-field standard. Reports
what is non-conforming, inline, grouped by Area. Read-only by default; fixing is opt-in
and routes each flagged task through `task-clarify`.

This skill never touches raw INBOX tasks. Capture is deliberately raw (SPEC.md design
principle 2); a raw task missing a priority is correct, not a defect. Validation only
judges tasks that have already graduated past clarify.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List: `901103548796`
- Technology space (Area folders): `90114184448`
- Config file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml` (holds `last_reviewed_field_name`, `andy_user_id`)
- Andy's ClickUp user ID: `75395581` (`andy_user_id`; SPEC.md Assignment rule)
- System registry: `/Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml` (schema 3; resolves list ids to Area / project names)

## The required-field standard (authoritative copy in SPEC.md)

A graduated task (status ACTIVE, BLOCKED, or SOMEDAY) is **conforming** when all of:

| Field | Rule |
|---|---|
| Title | Non-empty. |
| Status | One of ACTIVE / BLOCKED / SOMEDAY. (INBOX is out of scope, not a failure.) |
| Priority | Set (urgent / high / normal / low). ClickUp's "no priority" fails. |
| Area assignment | Lives in a Technology Area list (project, workflow, or Area Inbox) **or** intentionally in Personal List. Both pass; the check is only that it is filed somewhere legitimate, never archived. |
| Next action | `## Next action` section present and non-empty. This is the load-bearing field. |
| Last reviewed | The "Last reviewed" custom field has a value. |
| Due date | **Conditional.** Required only when priority is urgent or high. Optional otherwise. |
| Assignee | Andy (`75395581`) is among the task's assignees. |

Not checked (optional, never flagged): the `## Why` section.

## Pre-flight

1. Resolve scope. Default is the full universe. If the user narrowed it ("the Legal
   area", "overdue tasks"), translate to the right list ids via the registry or to a
   post-filter, and say what scope you are running.
2. Load the registry (schema 3; if it is the schema 2 `meatballs:` shape, stop and point
   to system-maker's migration). Cache the Area / project tree (names, scopes, list ids)
   for the session. Note which lists belong to the Project Archive folder and which
   projects are archived; those are excluded.
3. `clickup_filter_tasks` for graduated tasks across scope: `list_ids: ["901103548796"]`
   and `space_ids: ["90114184448"]`, `statuses: ["active", "blocked", "someday"]`
   (lowercase per the SPEC.md status convention). **Never** pass `inbox`. Exclude tasks
   in lists under the Project Archive folder and in archived projects.
   - **Zero-count guard (SPEC.md):** if `count: 0`, re-run once without the `statuses`
     filter at the same scope before trusting the empty result. A real empty universe is
     rare; an empty result usually means a case or scope mismatch.
4. `clickup_get_task` on each candidate (parallel, batched) to read priority, due date,
   description (for `## Next action`), and the "Last reviewed" custom field. Discover the
   "Last reviewed" field id per list via `clickup_get_custom_fields` at most once per list
   per session (SPEC.md field-ID memoization).

## Validation pass

For each task, evaluate the standard above and collect the failed checks. A task with
zero failures is conforming and does not appear in the report.

Edge handling during evaluation:

- **"Last reviewed" field missing on the list itself** (not just unset on the task):
  cannot validate that field there. Do not flag the field as failed; instead note the
  list once at the end under a "could not check Last reviewed on: <lists>" line. Skipping
  matches how clarify and stale-review treat the same gap.
- **Conditional due date:** only evaluate the due-date rule after reading priority. A
  normal/low task with no due date passes. An urgent/high task with no due date fails
  with reason "due date required at <priority>".
- **Personal List tasks** pass the Area-assignment check (Personal List is a legitimate
  home for tasks that fit no Area). Only an archived-location task fails it, and archived
  tasks are already excluded in pre-flight, so this check effectively never fails on its
  own. Keep it in the standard for completeness.
- **Assignee:** read the `assignees` array returned by `clickup_filter_tasks` in
  pre-flight (no extra `clickup_get_task` call needed). If Andy (`75395581`) is not among
  them, fail with reason "assignee (not assigned to Andy)". A task assigned only to
  someone else still fails this check, since the rule is that Andy is always an assignee.

## Report (inline only, no file written)

Group by Area (Personal List as its own group), then list each non-conforming task with
its failed checks and a deep link. Conforming tasks are summarized as a count only.

```
Task validation — <scope> — <N> tasks checked, <C> conforming, <F> need attention.

<Area name>
  • <task name> [link]
      missing: priority, next action
  • <task name> [link]
      missing: due date (required at high)

Personal List
  • <task name> [link]
      missing: last reviewed, assignee (not assigned to Andy)

(could not check Last reviewed on: <list names>)   ← only if applicable
```

Deep link: use the task url from `clickup_get_task` (the `url` field), formatted
`[<task name>](<url>)`.

If every task conforms: "All <N> checked tasks conform. Nothing to fix." Stop.

## Offer to fix (opt-in)

After the report, ask once: "Want to fix these now? I'll walk them one at a time." Accept
"yes" / "fix them" / "just the Legal ones" / "no".

On yes: for each flagged task, in report order, invoke `task-clarify` against that task
(it is already past INBOX, so clarify runs its "re-clarify" path: it will say the task
isn't INBOX status and proceed on confirmation, logging `re-clarified` rather than the
inbox-origin comment). Clarify's own gate then applies: it hard-stops only on an empty
next action and warns-and-proceeds on the rest. One task fully resolved before moving to
the next.

If the user narrows the fix set ("just the Legal ones"), only route those.

**Assignee fixes are a known partial case.** Clarify applies assign-if-unassigned: it
adds Andy only when a task has no assignees. A task flagged for assignee because it is
assigned *only to someone else* (a delegation) will not be auto-fixed by clarify, by
design, since the rule never overwrites a deliberate assignment. Surface it in the fix
walk with one line ("assigned to <name>, not Andy; add Andy as a co-assignee?") and, on
yes, add Andy alongside the existing assignee via `clickup_update_task`
(`assignees: ["<existing>", "75395581"]`). A task with no assignees at all is fixed
silently by clarify.

Reporting and fixing are fully separable: a user can run the report, leave, and act later.

## After fixing

```
Validation fix complete.
  Fixed:     <N>
  Skipped:   <M>
  Still open: <P>   ← tasks the user declined or that hard-stopped on next action
```

## Behavior rules

- Read-only until the user opts into fixing. The pass itself mutates nothing.
- One task at a time when fixing, never batch.
- The user is highly technical. No field explanations in the report; the field name is
  the explanation.
- Never use em-dashes in prose.
- Say "system" or "Area", never "meatball", even if the user says the old word.

## Edge cases

- **Empty scope after the zero-count guard re-run:** report "No graduated tasks in
  <scope>." and stop. Do not fall back to scanning INBOX.
- **Task in BLOCKED with a populated `## Waiting on` but no `## Next action`:** still
  flagged for missing next action. A blocked task should record the next action that
  unblocks it. Note this in the missing-line as "next action (blocked: what unblocks it?)".
- **Narrowed to "overdue tasks":** validate the same field standard, but pre-filter
  candidates to those with a due date before today. An overdue task missing a next action
  is the highest-value flag; surface those first.
- **Registry / live hierarchy drift** (folders or lists with no registry entry): defer to
  system-maker's drift onboarding before validating, same as clarify and stale-review.
- **User asks to validate INBOX anyway:** decline and explain once. Raw is allowed to be
  raw; if they want INBOX items shaped up, that is task-clarify's job, not validation.
