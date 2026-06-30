# plg-tasks (v4.3.0, unified edition)

System-wide terminology, data flows, and shared API conventions live in SPEC.md, the
authoritative spec for all ten skills. This README covers topology and operational
reference. When they disagree, SPEC.md wins.

Task management for Andy with ClickUp as the single source of truth. v2 restructured the
Technology space into PARA form: system folders are Areas exclusively; projects and
long-lived workflows are lists inside Area folders; each Area carries an "Inbox" list for
orphan tasks that fit the Area but no project. v3 rebrands "meatballs" as "systems"
(vocabulary + registry only; topology unchanged).

Requires the v2 restructure migration to have run (see plg-tasks-v2-spec.md in the
"Meatball and Task Unification" folder) and the v3 registry rebrand (.meatballs.yaml →
.systems.yaml, see Registry below). Do NOT run v3 skills against v1 topology or a
schema 1/2 registry; skills hard-stop on schema mismatch.

Legacy vocabulary: "meatball" = system. Deprecated 2026-06. Skill trigger descriptions
keep it as a silent alias so old phrasing still fires; never use it in output.

## Topology

```
Technology space (90114184448)
├── <Area folder>            = system (PARA Area)
│   ├── Inbox                = orphans that fit the Area but no project
│   ├── <project list>       = a project (type: project, has an end)
│   └── <workflow list>      = ongoing workflow (type: workflow, never archived)
├── Project Archive          = infrastructure folder; archived project lists dragged here (manual)
└── Archive (folderless list, 901113935599) = archived TASKS (distinct from Project Archive)

Personal List (901103548796)  = global capture inbox + tasks that fit no Area
```

- Clarify destinations are three-way: project list, Area Inbox, or Personal List.
- Area Inbox lists are never capture targets; tasks reach them only via clarify or moves.
- Folderless lists in Technology are ignored by all skills except the Archive task list.
- The MCP cannot move or delete lists. Archiving a project = registry flag + a manual
  drag into Project Archive, prompted and then verified on later runs.
- Statuses are space-scoped in Technology (verified at v1 migration); new folders and
  lists inherit them automatically.

## Skills

| Skill | Purpose |
|---|---|
| `task-briefing` | Interactive morning briefing. Area / Project display, dual system check (Personal List orphans >= 5; any Area Inbox >= 5). |
| `task-capture` | Create a raw INBOX task in Personal List, assigned to Andy. |
| `task-clarify` | Triage an INBOX task. Q2 is two-level: Area by scope, then project list or Area Inbox (the friction-free default). Applies assign-if-unassigned. |
| `task-update` | Modify a task. Daily-log hook on done; project archive hook when a project list empties. |
| `task-stale-review` | Walk stale tasks one at a time; Inbox tasks get a "file to project?" check. |
| `task-validate` | On-demand data-quality audit of graduated tasks (ACTIVE/BLOCKED/SOMEDAY; INBOX skipped) against the required-field standard. Inline report grouped by Area; opt-in fix routes flagged tasks through task-clarify. Read-only by default. |
| `task-sweep-connectors` | Sweep Calendar/Drive/Slack into INBOX tasks with incremental windows. Slack signal is narrow: mentions of Andy plus DMs. Delegates Gmail to task-sweep-gmail via the coverage gap-check. |
| `task-sweep-gmail` | Gmail arm of the sweep (formerly standalone gmail-triage). Classifies internally (P1-P4), creates raw INBOX tasks, marks noise read, learns preferences. No labels, drafts, or digests. Scheduled 8:30am/1pm weekdays. |
| `task-blacklist` | Manage sweep blacklist `.sweep-blacklist.yaml`. Unchanged from v1. |
| `system-maker` | Manage Areas and projects: strict-bar Area proposals, substance-tested project proposals, tier 1 orphan review, tier 2 per-Area inbox review, task migration, project/Area archiving, drift onboarding, registry schema 3. Formerly meatball-maker. |

The Priority Universe dashboard is a separate Cowork artifact, not a plugin component.
v3 dashboard renders each system as a star (color temperature = freshness) with its
project/workflow lists as orbiting planets; Inbox lists render as barren gray planets;
Personal List and Project Archive are never rendered.

## Registry schema 3 (.systems.yaml)

Schema 3 = schema 2 with three renames: file `.meatballs.yaml` → `.systems.yaml`,
top-level key `meatballs:` → `systems:`, infrastructure flag `system:` →
`infrastructure:` (renamed to avoid colliding with the new vocabulary). Entry shape is
otherwise identical. Pre-rebrand registry preserved as `.meatballs.yaml.v2-backup`.

```yaml
schema: 3
systems:
  - name: AI platform
    folder_id: "90118043054"
    inbox_list_id: "901113931135"
    scope: Evaluation, rollout, and governance of AI tooling.
    created: 2026-01-15
    projects:
      - name: Cowork rollout
        list_id: "901114000001"
        type: project       # project | workflow
        scope: Get Cowork deployed to all PLG staff.
        created: 2026-06-15
        # archived: <date>
  - name: Project Archive
    folder_id: "..."
    infrastructure: true
declined: []                # entries carry level: area | project (+ area name)
```

Fit-matching judges scope sentences at both levels. Archived entries persist forever as
the historical record, excluded from fit-matching and migration. Creation bars: Areas
need an ongoing responsibility no existing scope covers even loosely (substance alone
insufficient); projects need misfit vs sibling project scopes plus the substance test;
Area Inbox is always the no-friction fallback.

## ClickUp topology constants

- Workspace: `9011145862`
- Capture inbox: "Personal List" `901103548796` in Andy Nelsen's Space `90110749748`
  (private; the MCP cannot enumerate this space, but direct list/task access by ID works)
- Areas: folders in the Technology space `90114184448`
- Archive (tasks): list ID in `.clickup-config.yaml`. Never hard-delete.
- Andy's ClickUp user ID: `75395581`

Task universe (briefing, stale review, dedupe): all tasks in Personal List plus all lists
in Technology Area folders, excluding the Project Archive folder and archived projects.

## Status and field mapping

Unchanged from v1.x:

- `INBOX`: the list's default "to do" status, renamed.
- `ACTIVE`, `BLOCKED`, `SOMEDAY`: custom statuses in the **Active** group.
- `DONE`: custom status in the **Done** group. Done-group tasks set `date_done`, are not
  considered overdue, and remain open for `include_closed: false` queries. Skills must
  select open tasks with an explicit statuses filter, never by `include_closed: false`
  alone, and must pass status names lowercase (`["inbox", "active", "blocked",
  "someday"]`): `clickup_filter_tasks` matches case-sensitively against the workspace's
  lowercase names. See SPEC.md for the full convention including the zero-count guard.
- `Complete` (ClickUp's mandatory Closed status): never set by skills; treat as
  DONE-equivalent when the user closed it in the UI.

Description template used by all skills:

```markdown
## Why

<one or two sentences>

## Next action

<concrete next physical action>

## Waiting on

- <blocker>            (section present only when blocked)
```

Swept tasks additionally start their description with metadata lines:

```
Source: <thread subject / meeting title / file title / Slack channel or DM sender> (<gmail|calendar|drive|slack>)
Source date: YYYY-MM-DD
Project hint: <area-level slug>
Permalink: <slack message permalink>   (slack only, when available)
```

## Local files (vault, not task state)

Directory: `/Users/andynelsen/Documents/Brian/10 Tasks/`

- `.clickup-config.yaml`: runtime config (`archive_list_id`, `andy_user_id`,
  `last_reviewed_field_name`). Skills read it at start; if missing, fail with a pointer
  to MIGRATION.md.
- `.sweep-blacklist.yaml`: sweep blacklist (managed by task-blacklist).
- `.systems.yaml`: registry, schema 3 (managed by system-maker; read by task-clarify,
  task-briefing, task-update, task-stale-review).
- `.meatballs.yaml.v2-backup`: pre-rebrand schema 2 registry snapshot (rollback).
- `.meatballs.yaml.v1-backup`: pre-restructure registry snapshot (rollback).
- `.sweep.log`: append-only sweep audit log.
- `.gmail-triage-state.json`: task-sweep-gmail incremental marker + thread dedupe ledger.
- `.gmail-preferences.md`: task-sweep-gmail classification rules, VIP list, correction log.
- `.clickup-queue.md`: capture fallback queue (flush rules in task-capture Step 3).
- `.migration-manifest.txt`: rollback index, appended by both the v1 vault import and the
  v2 restructure.

State lives in the vault, never in the plugin folder: the plugin directory is a read-only
cache replaced wholesale on every update.

## MCP notes (learned by probing, do not assume otherwise)

- Tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`.
- `clickup_filter_tasks` returns only: id, name, status, url, priority, assignees, tags,
  due_date, list. Use `clickup_get_task` for custom fields and descriptions.
- `clickup_get_workspace_hierarchy` returns a nested tree:
  `{hierarchy: {root: {children: [{type: "space", children: [{type: "folder", children:
  [{type: "list"}]}]}]}}}`. Folderless lists appear as direct space children.
- `clickup_update_task` / `clickup_create_task` accept `custom_fields: [{id, value}]`;
  date values as `YYYY-MM-DD` strings. Discover the "Last reviewed" field ID per list at
  runtime via `clickup_get_custom_fields`.
- There is NO move-list or delete-list operation. Lists change folders only via manual UI
  drag. Plan around this; never promise otherwise.
- `clickup_create_task` `tags` requires tags to already exist in the space.
- Task creation date cannot be backdated; sweep stores the source date in the description.
- No checklist tools; blockers go in the `## Waiting on` description section.
- The connector intermittently times out. Retry once before declaring failure.
- Slack: tool prefix is session-specific; resolve at runtime. Andy's Slack user ID is
  `U055SAT6ZNY`. Mention search uses `<@U055SAT6ZNY>`; DM search uses `to:me` with
  `channel_types: "im"`. Slack search is capped at 20 results per call; paginate via the
  returned cursor. Slack has no dedicated state file: the existing `.sweep.log`
  incremental marker covers all connector sources including Slack.

## Integration with plg-log

`task-update` calls into the `daily-log` skill (plg-log plugin) when a task transitions
to DONE, offering to log the completion. Opt out per task with the `no-log` tag.

## History

- v4.3.0 (2026-06-30): task assignment. Every task is owned by Andy. Capture and both
  sweeps set him as assignee at creation; clarify, stale review, and the briefing's inbox
  triage (auto-snooze and the clarify hand-off) apply assign-if-unassigned. The rule
  never overwrites an existing assignee (a deliberate delegation is preserved); on a
  brand-new task it reduces to always-assign. Identity is `andy_user_id` in
  `.clickup-config.yaml` (`75395581`). task-validate now audits assignee and the opt-in
  fix re-applies the rule via clarify (offering to add Andy as a co-assignee on tasks
  delegated to someone else). New Assignment section in SPEC.md; assignee added to the
  required-field standard. No new state files; uses the `assignees` field already
  returned by `clickup_filter_tasks`.
- v4.2.2 (2026-06-25): verified the Slack connector against the live workspace and
  hardened task-sweep-connectors. Searches now pin `response_format: detailed` (for
  permalink + ts) and `include_context: false`; documented the 20-result cap, cursor
  pagination, and the seconds-only `after` timestamp. No behavior change. Reconciles the
  orphaned v4.2.1 hand-bump where the Slack section first shipped without a changelog entry.
- v4.2.0 (2026-06-15): Slack added to task-sweep-connectors as a third source (folded in
  directly like Calendar/Drive, not a separate arm). Signal is narrow: channel messages
  @-mentioning Andy (`U055SAT6ZNY`) plus DMs to him; bare visibility mentions and his own
  messages dropped at extraction. New blacklist scopes `slack_channel` and `slack_dm`.
  Swept Slack tasks carry `(slack)` source and an optional `Permalink:` line. No new state
  file; `.sweep.log` covers Slack's incremental window.
- v4.1.0 (2026-06-12): required-field standard. New task-validate skill (on-demand,
  read-only audit of graduated tasks against the standard; inline report grouped by Area;
  opt-in fix via task-clarify). task-clarify becomes the explicit enforcement gate (empty
  next action hard-stops graduation, other gaps warn-and-proceed). Conditional due-date
  rule: required only at urgent/high priority. SPEC.md gains the Required-field standard
  section. No new state files; validation writes nothing.
- v4.0.0 (2026-06-12): unification. gmail-triage absorbed as task-sweep-gmail (labels,
  drafts, digest removed; raw ClickUp capture + noise mark-read + learning retained);
  task-sweep-connectors drops Gmail, gains incremental windows and the Gmail coverage
  gap-check (repo synced to the production-hardened behavior); lowercase status
  convention and zero-count guard enforced across all skills; session caches for
  hierarchy and field IDs; Gmail state moved to 10 Tasks/ dotfiles; _inbox.md retired;
  SPEC.md added as the authoritative system specification.
- v3.0.1: system-maker rename support. Explicit rename mode ("rename X to Y":
  ClickUp rename + registry `name`/`renamed_from` update) and drift-detection name sync
  for renames done in the ClickUp UI. Inbox lists and archived entries are never renamed.
- v3.0.0: rebrand meatballs → systems. Registry schema 3 (`.systems.yaml`, key
  `systems:`, flag `infrastructure:`), meatball-maker → system-maker, all copy rewritten;
  "meatball" survives only as a silent trigger alias. Priority Universe dashboard
  (star/planet motif) replaces the meatball dashboard.
- v2.0.0: PARA restructure (Areas/projects/Inboxes, registry schema 2, satellite
  dashboard, Project Archive).
- v1.2.0: meatball-maker migration mode + archiving.
- v1.x: ClickUp back-end (replaced vault-resident v0.2.x). MIGRATION.md documents the
  one-time vault → ClickUp import and the status/field setup that v2 still relies on.
