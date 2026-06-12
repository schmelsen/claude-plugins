---
name: system-maker
description: >
  Manage Andy's "systems": PARA Areas (folders in the ClickUp Technology space) and the
  project/workflow lists inside them, plus the registry at
  /Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml (schema 3). Modes: inline
  (invoked by task-clarify when a task misfits at the Area or project level), batch tier 1
  ("run a system review", "cluster my orphan tasks", "do any of my personal tasks need a
  new project?"), batch tier 2 / inbox review ("review the X inbox", "carve projects out of
  X", "sort the X inbox into projects"), migration ("migrate tasks from X to Y", "move
  these tasks to a different project"), and project archiving ("archive the X project",
  "X is finished, retire it"). Also handles drift onboarding (unregistered folders or
  lists found in Technology) and metadata edits ("update the scope for X", "mark X as a
  workflow", "rename X to Y"). Never creates folders or lists without explicit user
  approval. Legacy
  alias (deprecated 2026-06, still triggers): "meatball", as in "run a meatball review".
---

# System Maker Skill

A "system" is an Area: a folder in the Technology space representing a permanent area
of responsibility (PARA). Inside each Area folder live lists: projects (work with an
end), workflows (ongoing, long-lived), and exactly one "Inbox" list holding orphan tasks
that fit the Area but no project. This skill proposes and creates Areas and project
lists, runs reviews, relocates tasks, archives finished projects, and maintains the
registry.

Vocabulary: "system" replaced "meatball" in 2026-06 (v3.0.0). Understand the old word
when the user says it; never use it in output.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List (capture inbox + no-Area orphans): `901103548796`
- Technology space (Area folders): `90114184448`
- Registry: `/Users/andynelsen/Documents/Brian/10 Tasks/.systems.yaml`
- Config file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml`
- "Project Archive" folder: registry entry with `infrastructure: true` (holds archived
  project lists, dragged there manually; see Archiving a project)

## Registry format (schema 3)

Schema 3 = schema 2 with renames only: key `meatballs:` → `systems:`, flag `system:` →
`infrastructure:`. Entry shape unchanged.

```yaml
schema: 3
systems:                    # a system IS an Area
  - name: AI platform
    folder_id: "90118043054"
    inbox_list_id: "901113931135"
    scope: Evaluation, rollout, and governance of AI tooling.
    created: 2026-01-15
    # archived: <date>      # whole-Area end of lifecycle; rare
    projects:
      - name: Cowork rollout
        list_id: "901114000001"
        type: project       # project | workflow
        scope: Get Cowork deployed to all PLG staff.
        created: 2026-06-15
        # archived: <date>  # project end of lifecycle; entry never removed
  - name: Project Archive
    folder_id: "..."
    infrastructure: true    # excluded from fit-matching, reviews, migration, dashboard
declined:
  - proposed_name: Warehouse wifi
    level: project          # area | project
    area: Platform Admin    # present when level == project
    task_ids: ["abc123"]
    declined: 2026-06-01
    never: false
```

Scope sentences are the contract for what belongs where. Fit-matching judges against
scope sentences at BOTH levels, never just names. Archived entries (Area or project)
stay in the registry permanently as the historical record and are excluded from
fit-matching and migration. `infrastructure: true` entries are infrastructure, not
content.

## Run preamble (every invocation, all modes)

1. **Load registry.** Missing file or `schema` != 3: STOP, with one exception. If
   `.systems.yaml` is missing or carries `schema: 2` but a schema 2 registry exists
   (key `meatballs:`, flag `system:`), the v3 rebrand hasn't been applied: offer the
   in-place migration (rename key to `systems:`, flag to `infrastructure:`, set
   `schema: 3`, write `.systems.yaml`, preserve the old file as
   `.meatballs.yaml.v2-backup`). Any other shape (schema 1, malformed): point to the v2
   migration runbook (plg-tasks-v2-spec.md). Do not backfill or improvise.
2. **Drift detection.** Fetch the Technology hierarchy (`clickup_get_workspace_hierarchy`,
   `space_ids: ["90114184448"]`, depth 2), reusing a hierarchy already fetched this
   session (SPEC.md hierarchy cache; e.g. by task-clarify); refetch only after a
   structural write. Ignore folderless lists entirely. Then:
   - Folder with no registry entry: created manually. Onboard as an Area: propose a scope
     sentence (peek at its tasks), user confirms or corrects, write the entry. If it has
     no "Inbox" list, offer to create one (`clickup_create_list_in_folder`); a registered
     Area without `inbox_list_id` is incomplete.
   - List inside a registered Area with no projects entry and not the Inbox list: onboard
     as a project: ask type (project | workflow) and a one-line scope (propose both),
     write the nested entry.
   - Registry entries whose folder or list no longer exists in ClickUp: remove the entry
     (unless archived; archived entries persist regardless) and mention it in one line.
   - **Name sync.** Registry entry whose folder or list still exists (matched by id) but
     carries a different live name: it was renamed in the ClickUp UI. Sync the registry
     `name` to the live name and set `renamed_from: <old registry name>` (if
     `renamed_from` already exists, keep the original earliest value). Mention it in one
     line. Exception: an Area's Inbox list renamed away from "Inbox" breaks inbox
     detection in the dashboard; offer to rename it back via `clickup_update_list`
     instead of syncing. Archived entries: never sync, never rename; their names are the
     record.
3. **Declined cleanup (lazy).** For each `declined` entry, check `task_ids` against
   ClickUp (`clickup_get_task`, parallel). Remove ids whose tasks are archived or DONE.
   Drop entries with no live ids left, unless `never: true`. Save if changed.

## The bars for creation

Two different bars, applied in order during any proposal flow:

1. **Area bar (STRICT).** A new Area requires: no existing Area scope covers the work
   even loosely, AND the theme is an ongoing area of responsibility, not a deliverable.
   The substance test alone is NOT sufficient. Areas are rare; when in doubt, the task
   stays in Personal List.
2. **Project bar.** Within a matched Area: no project scope fits without semantic
   stretching, AND the task passes the substance test (reads like the first task of a
   deliverable or an ongoing workflow). Failing substance → the Area's Inbox, which is
   always the friction-free default.

Batch relaxation: 2 or more tasks clustering on one theme passes the substance test even
if each looks small alone. Declined suppression applies at both levels: a suppressed
theme (declined with no new task since, or `never: true`) is never re-proposed.

## Mode 1: inline (called from task-clarify Q2)

task-clarify hands over a single task plus what already matched:

- **No Area fits:** apply the Area bar. Fails → return "stays personal", nothing
  recorded. Passes → one proposal in one exchange:

  > No Area covers this. New Area? Name: "<2-4 words>", scope: "<one sentence>".
  > Create it (with an Inbox list), or keep the task personal?

  Accept → Creating an Area below, then continue the clarify against the new Area.
  Decline → stays personal; `declined` entry with `level: area`.

- **Area matched, no project fits:** recommend the Area's Inbox by default. Apply the
  project bar; only if it passes, offer in one exchange:

  > This fits <Area> but no project there. Options: drop it in <Area>'s Inbox, or new
  > project? Name: "<2-4 words>", type: <project|workflow>, scope: "<one sentence>".

  Accept project → Creating a project below, return the new list id to task-clarify.
  Inbox → return the Area's `inbox_list_id`. Decline-with-prejudice ("never") →
  `declined` entry with `never: true`.

Keep it to one exchange. The user is mid-triage; don't open a sub-interview.

## Mode 2, tier 1: system review (Personal List orphans)

1. **Orphan pool:** `clickup_filter_tasks` on Personal List, `statuses: ["active",
   "someday"]` (lowercase per the SPEC.md status convention). Clarified-but-personal
   tasks. INBOX status excluded (not yet clarified).
2. **Cluster** against registry scopes (both levels) and against each other. Buckets:
   - **Re-file candidates:** orphans that fit an existing Area. Sub-resolve each: fits a
     project's scope → propose moving to that project list; fits the Area but no project
     → propose the Area's Inbox. "These 2 fit 'AI platform / Cowork rollout', move them?"
   - **New Area candidates:** clusters passing the Area bar. Rare by design.
   - **New project candidates:** clusters of 2+ on one theme within a matched Area, or a
     single orphan passing the strict substance test. Suppress declined themes.
   - **Leave alone:** everything else; report the count only.
3. **Propose** one cluster at a time, one exchange each, listing member tasks. Accept →
   create (if needed) and move members (`clickup_move_task`, parallel). Decline →
   `declined` entry with member task ids and the right `level`.
4. **Close:** "<N> created (<A> areas, <P> projects), <M> tasks re-filed, <K> declined,
   <J> left personal."

## Mode 2, tier 2: inbox review (carve projects out of an Area's Inbox)

Triggered by "review the <Area> inbox", "carve projects out of <Area>", or the briefing
hook. Also the standard post-migration sorting flow.

1. Resolve the Area from the registry. `clickup_filter_tasks` on its `inbox_list_id`,
   `statuses: ["active", "someday", "blocked"]` (lowercase per the SPEC.md status
   convention).
2. Cluster the inbox tasks: against the Area's existing project scopes (re-file
   candidates) and against each other (new project candidates, 2+ tasks or one passing
   strict substance). Suppress declined themes scoped to this Area.
3. Propose one cluster at a time, one exchange each. Accept new project → Creating a
   project, move members. Accept re-file → move members. Decline → `declined` entry,
   `level: project`, `area: <name>`.
4. Tasks that fit no cluster stay in the Inbox; that is their home, not a failure.
5. Close: "<P> projects created, <M> tasks filed, <R> remain in <Area>'s inbox."

### Briefing hook (both tiers)

task-briefing calls this after inbox triage. Tier 1: net Personal List orphan count
(minus suppressed declines) >= 5 → offer a system review. Tier 2: any Area Inbox with
>= 5 ACTIVE/SOMEDAY tasks → offer an inbox review for that Area. Each offer is one line,
at most once per briefing; declines are not recorded.

## Creating an Area

Only after an explicit accept. In order:

1. `clickup_create_folder` in Technology space with the confirmed name.
2. `clickup_create_list_in_folder` named `Inbox`.
3. Registry entry (name, folder_id, inbox_list_id, scope, created = today,
   `projects: []`).
4. Move the triggering task(s) per their destination (a new project list inside it, or
   the new Inbox).

Statuses are space-scoped in Technology (verified at v1 migration); new folders and
lists inherit them. No manual status setup.

If step 1 or 2 fails: stop, report, write nothing to the registry. Name collision with
an existing folder: fit-matching missed it; re-check that folder's scope instead of
creating a duplicate.

## Creating a project

Only after an explicit accept, inside a confirmed Area:

1. `clickup_create_list_in_folder` in the Area's folder with the confirmed name.
2. Nested registry entry (name, list_id, type, scope, created = today).
3. Move the triggering task(s) to it.

Failure handling identical to Area creation. Name collision with an existing list in
that folder: re-check that project's scope instead of duplicating.

## Mode 3: migration (relocate tasks)

User-initiated relocation between lists ("migrate tasks from X to Y", "move these to a
different project").

1. **Resolve the source**: a project list, an Area Inbox, or Personal List. Archived
   projects and Areas are never a source: their contents are the record and stay put.
2. **Resolve the task set.** Default: all open tasks in the source; the user can name a
   subset. Closed tasks never migrate.
3. **Resolve the destination**: an existing project list or Area Inbox (check moved
   tasks against the destination's scope; mismatch → ask whether to widen the scope in
   the registry or proceed anyway), or a new Area/project via the standard creation
   flows. Archived entries and `infrastructure: true` entries are never destinations.
4. **Move** with `clickup_move_task`, parallel. Report per-task failures individually;
   partial migration loses nothing.
5. **Source aftermath.** A `type: project` list now empty of open tasks → offer the
   project archive flow. Workflows and Inboxes get no such offer. Lists cannot be moved
   or deleted via the MCP; never suggest deleting one.

## Renaming an Area or project

User-initiated ("rename X to Y"). In order:

1. Resolve X in the registry (Area or nested project/workflow). Archived entries are
   never renamed. An Inbox list is never renamed away from "Inbox" (dashboard inbox
   detection is name-based); explain and stop if asked.
2. Apply in ClickUp: `clickup_update_list` for a project/workflow list,
   `clickup_update_folder` for an Area.
3. Update the registry entry: `name: <new>`, `renamed_from: <old>` (keep the earliest
   original if `renamed_from` already exists). Scope is unchanged; offer a scope rewrite
   only if the user volunteers one.
4. Confirm in one line. Renames done directly in the ClickUp UI are caught later by
   drift detection's name sync.

## Archiving a project

End of lifecycle for a `type: project` list. Offer when its last open task closes or
moves away (task-update and Mode 3 surface this), or on explicit request. Workflows are
never offered archive.

1. Set `archived: <today>` on the nested registry entry. The entry never leaves the
   registry; archived projects are excluded from fit-matching, reviews, and migration.
2. Prompt the one manual step: "Drag '<list name>' into the Project Archive folder in
   ClickUp." The MCP cannot move lists between folders; this is UI-only.
3. **Verification nag:** on every subsequent run's drift detection, if an archived
   project's list still sits in its old Area folder, remind in one line. Stop after the
   drag is observed (the list appears under the Project Archive folder).

The list and its tasks are the permanent project record: never deleted, never
re-purposed, never renamed. New work on a similar theme gets a new project list.

## Archiving an Area

Rare. Only on explicit request or an accepted offer when every project inside is
archived and the Inbox is empty:

1. Set `archived: <today>` on the Area's registry entry. Entry never removed.
2. Archive the folder in ClickUp (`clickup_update_folder`) if supported; otherwise leave
   it. The registry flag is authoritative either way.

## Behavior rules

- Never create a folder or list, move a task, or write the registry without an explicit
  accept.
- Never delete or suggest deleting lists or folders. Archival is flag + manual drag.
- One proposal at a time, one exchange each. Always recommend; let the user react.
- Decline suppression is evidence-based: a declined cluster reopens only when it gains a
  new task. Time alone never reopens it.
- The user is highly technical. Terse prose, no field explanations.
- Never use em-dashes in prose.
- Say "system", never "meatball", even when the user says the old word.

## Edge cases

- Registry is malformed YAML: stop, show the parse error, offer to restore from the
  `.meatballs.yaml.v2-backup` / `.meatballs.yaml.v1-backup` lineage or hand-fix. Don't
  overwrite a file you can't read.
- Registry has `schema: 2` shape (key `meatballs:`, flag `system:`): offer the in-place
  v3 rebrand migration described in the run preamble.
- Registry has `schema: 1` shape (flat entries with `type:`): stop, point to the v2
  migration runbook.
- ClickUp unreachable: retry once, then stop. The registry is never updated speculatively.
- User accepts a proposal but wants a different name/type/scope: take their values.
- A declined theme overlaps a newly created Area or project: drop the declined entry; the
  creation supersedes it.
- Tier 1 review with an empty orphan pool: "No orphan tasks in Personal List." Done.
- Tier 2 review on an Area whose Inbox is empty: "<Area>'s inbox is empty." Done.
- An Area folder missing its Inbox list (deleted manually): flag it, offer to recreate,
  update `inbox_list_id`.
- Task that fits two Areas equally: ask, one line, two options. Never guess silently.
