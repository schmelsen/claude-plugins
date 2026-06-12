# Migration runbook: vault → ClickUp

One-time procedure. Run in a Cowork session with BOTH the vault (`/Users/andynelsen/Documents/Brian`) connected and the ClickUp connector authenticated. Phases 2 and 3 are executed by Claude; Phase 1 is manual ClickUp UI work (the MCP cannot manage statuses, custom fields, or tags).

## Phase 1: ClickUp setup (manual, ~10 minutes)

### 1.1 Statuses

ClickUp status model (per the "Manage task statuses" help article): statuses belong to groups. **Active** and **Done** groups accept custom statuses; **Closed** does not (Complete is the only Closed status, rename-only); a fourth "Not started" group exists only via ClickApp, which this plan does not assume. Done-group semantics that this design relies on: entering a Done-group status sets `date_done` (the wins query filters on it), Done tasks are not considered overdue, and Done tasks stay "open" for include_closed purposes (which is why the skills query open tasks by explicit status names). One side effect to know: applying a Done-group status clears the task's dependencies; plg-tasks doesn't use dependencies, so this is harmless.

Configure each relevant location as follows, exact names:

- Rename the default "to do" status to `INBOX`.
- Add `ACTIVE`, `BLOCKED`, `SOMEDAY` to the **Active** group, in that order after INBOX.
- Add `DONE` to the **Done** group.
- Leave `Complete` (Closed) untouched. Skills never set it; a task the user closes manually is treated as DONE-equivalent.

Where:

- **Andy Nelsen's Space** (private, id 90110749748): set at space level so Personal List and the Archive list inherit (statuses set on a Space are inherited by its Folders and Lists). Note the rename means the 3 currently open "to do" tasks in Personal List become INBOX and will surface in the next briefing's triage; that's correct, they're untriaged from this system's point of view. Existing "complete" tasks stay Closed and count as done history.
- **Technology space** (id 90114184448): the space is shared, so don't change space-level statuses. Set custom statuses at the **folder** level for each project folder (Create/edit folder → Statuses tab → "Use custom statuses"); the folder's list inherits them. Per-list override works too if a folder ever holds mixed-purpose lists.

Status colors are cosmetic; pick anything. The skills hard-fail with a pointer here when a list lacks these statuses. Folders you skip simply can't hold plg-tasks-managed tasks until configured.

Permissions: owners, members, and admins can create, edit, and delete statuses by default, so no admin action is needed beyond your own account.

### 1.2 Custom field

Create a **date** custom field named exactly `Last reviewed`:

- In Andy Nelsen's Space (applies to Personal List + Archive).
- In the Technology space (or per list if field sprawl is a concern).

Skills discover the field ID at runtime via `clickup_get_custom_fields`; no ID needs recording.

### 1.3 Tag

Create the tag `no-log` in both spaces (tags are space-scoped). Used to opt a task out of the daily-log hook on completion. Optional; skip if you never use the opt-out.

## Phase 2: Archive list + config file (Claude executes)

1. Create the Archive list. DONE 2026-06-10, second attempt: list ID `901113935599`, a folderless list in the Technology space (https://app.clickup.com/9011145862/v/l/li/901113935599). The first attempt placed it in space 90110749748, which turned out to be the hidden system space backing ClickUp's built-in Personal List feature: it has no space settings UI, list status edits don't stick, and list names mutate. Do not place anything there besides Personal List itself. The orphaned first list (id 901113935026) can be deleted by Andy via its URL or ignored. Skip this step on re-run.
2. Write `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-config.yaml`. DONE 2026-06-10:

   ```yaml
   # plg-tasks runtime config. Written by MIGRATION.md Phase 2.
   archive_list_id: "901113935599"
   andy_user_id: "75395581"
   last_reviewed_field_name: "Last reviewed"
   ```

3. Smoke test: create a task in Personal List with status `INBOX`, flip it to `ACTIVE` then `DONE`, verify it then appears in a `clickup_filter_tasks` call with `date_done_from: <today>` (confirms DONE is correctly in the Done group), set `Last reviewed` to today via custom_fields, comment on it, move it to Archive, confirm each step succeeds. Then delete the smoke-test task (explicitly exempt from the no-hard-delete rule). Any failure means Phase 1 is incomplete; stop and report which step failed.

   PASSED 2026-06-10 end to end. Observations recorded for the import phase: Personal List's custom statuses are list-scoped (`sc901103548796_*`); Technology's are space-scoped (`p90114184448_*`); status names are matched case-insensitively by the API; "Last reviewed" (field id `20c4e28f-b564-45be-9d4c-d9a397648ef2`) is available in both scopes and survives cross-space moves; cross-space move preserves a same-named status.

## Phase 3: Vault import (Claude executes)

Source: `/Users/andynelsen/Documents/Brian/10 Tasks/*.md` excluding `_inbox.md`, `Dashboard.md`, `Dashboard.html`.

### 3.1 Project mapping table

Before creating anything, build the mapping from vault `project:` slugs to Technology folders. Fetch folders (`clickup_get_workspace_hierarchy`, `space_ids: ["90114184448"]`), propose a mapping for every slug in use (legal, vendor-ops, product, marketing, ops, hr, exec-team, finance, security, ceo-comms, plus any strays), and have Andy confirm it. Slugs with no sensible folder map to "stays in Personal List". Do not create folders without explicit confirmation.

### 3.2 Task import

For each task file with `status` in {active, blocked, someday}:

- `clickup_create_task` in the mapped folder list (or Personal List per 3.1):
  - `name`: `title` frontmatter
  - `status`: ACTIVE / BLOCKED / SOMEDAY per `status`
  - `priority`: P0→urgent, P1→high, P2→normal, P3→low
  - `due_date`: `due` if set
  - `markdown_description`: `## Why` and `## Next action` sections carried over verbatim; if `needs:` is non-empty, add `## Waiting on` with one bullet per item
  - `custom_fields`: `Last reviewed` = the file's `last_reviewed` value (preserves staleness; do NOT reset to today)
- Entire `## Log` section → ONE comment, prefixed `Imported log from vault:`, entries verbatim.
- `log_on_done: false` in frontmatter → add the `no-log` tag.
- Append a line to `/Users/andynelsen/Documents/Brian/10 Tasks/.migration-manifest.txt`: `<task id> | <task URL> | <vault filename>`. This manifest is the rollback index.

Tasks with `status: done` and files already in `50 Archive/` are NOT imported. They stay in the vault as history.

### 3.3 Inbox import

From `_inbox.md`, each uncleared bullet (`- [ ] YYYY-MM-DD HH:MM — text [project]`):

- `clickup_create_task` in Personal List, `status: INBOX`, `name`: bullet text minus timestamp and project tag.
- `description`:

  ```
  Source: vault _inbox.md
  Source date: <bullet's date>
  Project hint: <project tag if present>
  ```

  The `Source date` preserves the briefing's aging behavior across the migration.

- Append each created task to `.migration-manifest.txt` as in 3.2 (use `_inbox.md` as the filename column).

Struck bullets (`- [x]`) are not imported.

### 3.4 Validation

- Count check: vault active+blocked+someday task files == tasks created; uncleared bullets == INBOX tasks created. Report both.
- Spot-check 3 tasks (one with due date, one blocked with needs, one someday): verify status, priority, due, description sections, Last reviewed value, and the imported-log comment.
- Run a no-op sweep dedupe dry-run if convenient: a fresh sweep the next day must not re-add migrated items.

### 3.5 Retire the vault task folder

1. Rewrite `/Users/andynelsen/Documents/Brian/10 Tasks/README.md` (create if absent):

   ```markdown
   # Tasks moved to ClickUp

   As of <date>, task state lives in ClickUp (Personal List + Technology space
   project folders). This folder retains only plg-tasks config and audit files:
   .clickup-config.yaml, .sweep-blacklist.yaml, .sweep.log, .clickup-queue.md,
   and historical task files preserved as read-only history.
   ```

2. Leave imported task `.md` files in place but prepend `migrated: <ClickUp task URL>` to each file's frontmatter, OR move them to `50 Archive/` wholesale. Andy's call at run time; default is move to `50 Archive/`.
3. In `_inbox.md`, strike every imported bullet (`- [ ]` → `- [x]`, append ` → clickup`).
4. Delete `Dashboard.html` and `Dashboard.md` only if Andy confirms; default is leave them (stale but harmless).

## Rollback

The import is additive on the ClickUp side and the vault is preserved (history files + archive). To roll back: move every task listed in `.migration-manifest.txt` to the Archive list (`clickup_move_task` per ID; `clickup_filter_tasks` has no creation-date filter, which is why the manifest exists), then reinstall plg-tasks v0.2.x. No data is destroyed in either direction.

## Post-migration

- Install plg-tasks v1.0.0 (this plugin), uninstall v0.2.x to avoid duplicate skill triggers.
- First briefing after migration will treat imported "Last reviewed" dates as-is; expect a meaty stale-review backlog if the vault had old dates.

## v3 registry rebrand (2026-06-10)

v3.0.0 renamed the vocabulary: "meatball" → "system". Registry changes, applied once:

- `.meatballs.yaml` → `.systems.yaml`
- top-level key `meatballs:` → `systems:`
- infrastructure flag `system:` → `infrastructure:`
- `schema: 2` → `schema: 3`
- old file preserved as `.meatballs.yaml.v2-backup`

Content is otherwise 1:1. Rollback: restore `.meatballs.yaml` from the v2 backup and
reinstall plg-tasks v2.0.0. system-maker offers this migration automatically when it
finds a schema 2 registry.

## v4 unification (2026-06-12)

One-time steps for the v4.0.0 release (gmail-triage absorbed as task-sweep-gmail).
Claude executes 1-3 on the first task-sweep-gmail run if not yet done; 4-5 are manual.

1. **Move Gmail state into the task state directory:**
   - `/Users/andynelsen/Documents/Brian/Inbox/preferences.md` →
     `/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-preferences.md`
   - `/Users/andynelsen/Documents/Brian/Inbox/triage-state.json` →
     `/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-triage-state.json`, dropping the
     `last_digest_message_id` field and per-thread `resolved` flags (digest and
     re-surfacing retired). Leave the originals in place suffixed `.v3-backup`.
2. **Import leftover `_inbox.md` lines:** every unchecked `- [P1]`/`- [P2]` line becomes
   a ClickUp INBOX task in Personal List with metadata (`Source: <subject> (gmail)`,
   `Source date:` from the triaged date, `Tier:`, `Thread:` link). Dedupe against the
   open corpus first. Flip imported lines to `- [x] ... → clickup`.
3. **Retire `_inbox.md`:** prepend a header note: "Retired 2026-06-12. All capture goes
   to ClickUp (plg-tasks v4). Kept as history." No skill writes to it again.
4. **Manual, Gmail:** the `! P1 Now`, `! P2 Soon`, `P3 Reference`, `P4 Noise` labels are
   abandoned in place. Delete them in Gmail settings whenever convenient; v4 never
   applies them.
5. **Manual, Settings > Capabilities:** after installing plg-tasks v4.0.0, uninstall
   the standalone `gmail-triage` and standalone `task-sweep-connectors` skills (both
   superseded; leaving them installed causes duplicate triggers). Update the scheduled
   tasks: retire the 9am/12pm/3pm triage schedule, add 8:30am and 1pm weekday
   task-sweep-gmail runs.

Rollback: restore the two `.v3-backup` state files to their old names and reinstall
the standalone gmail-triage skill from git history (tag pre-v4).
