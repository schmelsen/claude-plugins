# plg-tasks v4 System Specification

The unified specification for Andy's task system. Every skill in this plugin conforms
to this document. When a SKILL.md and this spec disagree, the spec wins and the skill
needs a patch. Last revised 2026-07-01 (v4.4.0).

## Design principles

1. **ClickUp is the single source of truth for tasks.** Every capture path ends in
   ClickUp. No vault file holds live task state. The vault holds config, audit logs,
   preferences, and queues only.
2. **One triage point.** Capture is always raw (status INBOX, no priority, no due
   date). All judgment happens in task-clarify. Capture-time intelligence is limited
   to metadata hints (`Source:`, `Source date:`, `Tier:`, `Project hint:`).
3. **One owner per source.** Each external source is scanned by exactly one skill.
   Gmail: task-sweep-gmail. Calendar + Drive + Slack: task-sweep-connectors. ClickUp is
   never a source.
4. **Incremental windows everywhere.** Recurring scans pull only what is new since
   their own last run (state marker), with a first-run fallback. No fixed re-scanning.
5. **Dedupe before create, always.** Anything that creates ClickUp tasks in bulk
   dedupes against the shared corpus first.
6. **Fail toward the queue, not toward loss.** ClickUp outages route captures to the
   fallback queue; the next capture, briefing, or sweep flushes it.

## Components

| Skill | Role | Sources | Destination |
|---|---|---|---|
| task-capture | Ad-hoc raw capture | User input | Personal List INBOX |
| task-sweep-gmail | Gmail arm of the sweep; inbox hygiene | Gmail | Personal List INBOX |
| task-sweep-connectors | Calendar/Drive/Slack sweep; Gmail gap-check delegator | Calendar, Drive, Slack, (Jira opt-in) | Personal List INBOX |
| task-clarify | Triage raw INBOX task into a specified, filed task | ClickUp | Area project / Area Inbox / Personal List |
| task-update | Mutate existing tasks; daily-log hook on done | ClickUp | ClickUp |
| task-briefing | Interactive morning walkthrough; invokes the others | ClickUp + state files | ClickUp |
| task-stale-review | Walk ACTIVE tasks not reviewed in 7+ days | ClickUp | ClickUp |
| task-blacklist | Manage sweep skip patterns | User input | `.sweep-blacklist.yaml` |
| task-validate | On-demand data-quality audit of graduated tasks; opt-in fix | ClickUp | Inline report (read-only) |
| system-maker | Manage Areas/projects and the registry | ClickUp + registry | ClickUp + `.systems.yaml` |

### Capture flow

```
user phrase ──────────────────► task-capture ─────────┐
Gmail (8:30a/1p + gaps) ──────► task-sweep-gmail ─────┼──► Personal List INBOX ──► task-clarify ──► Area/project
Calendar/Drive/Slack (on dem.)► task-sweep-connectors ┘         ▲                       │
                                      │ gap-check invokes        │                       ▼
                                      └──► task-sweep-gmail      └── task-briefing inbox triage
```

### Invocation graph

- task-briefing → task-clarify (triage choice), system-maker (dual system check),
  task-sweep-connectors (stale-sweep offer at close), task-sweep-gmail task-only mode
  (pre-flight, when the 8:30 run is missing)
- task-sweep-connectors → task-sweep-gmail task-only mode (Gmail coverage gap)
- task-clarify → system-maker inline mode (Area or project misfit)
- task-update → daily-log (plg-log) on DONE, unless `no-log` tag
- task-stale-review → task-clarify (per-task), process-interviewer (opt-in)
- task-validate → task-clarify (per flagged task, opt-in fix; re-clarify path)

## Terminology (authoritative)

| Term | Definition |
|---|---|
| **System / Area** | A PARA Area: a folder in the Technology space. Permanent responsibility. Never deleted, only archived. Legacy alias "meatball" (deprecated 2026-06): still triggers, never appears in output. |
| **Project list** | List in an Area with `type: project`. Has an end; archivable. |
| **Workflow list** | List in an Area with `type: workflow`. Ongoing; never archived. |
| **Area Inbox** | The one list named "Inbox" per Area. Orphans that fit the Area but no project. Never a capture target; reached only via clarify or moves. |
| **Personal List** | `901103548796`. Global capture inbox plus tasks fitting no Area. The only capture destination. |
| **Task universe** | All open tasks in Personal List plus all lists in Technology Area folders, excluding the Project Archive folder and archived projects. Scope for briefing, stale review, and dedupe. |
| **Raw task** | INBOX-status task from capture or sweep: no priority, no due date, optionally metadata lines. Awaiting clarify. |
| **Stale task** | ACTIVE task whose "Last reviewed" custom field is 7+ days old (no value: use creation date). |
| **Sweep** | A bulk scan of an external source that seeds raw tasks. Gmail sweep = task-sweep-gmail; connector sweep = task-sweep-connectors (Calendar, Drive, Slack). |
| **Tier (P1-P4)** | task-sweep-gmail's internal email classification. P1 direct ask, P2 real human mail, P3 legitimate automation, P4 noise. Distinct from ClickUp priority; recorded only as a `Tier:` metadata line. |
| **ClickUp priority** | P0=urgent, P1=high, P2=normal, P3=low. Set at clarify, never at capture. |
| **Metadata lines** | Leading description lines on swept tasks: `Source:`, `Source date:` (drives briefing aging), `Tier:` (gmail only), `Thread:` (gmail only), `Project hint:` (drives clarify Q2). |
| **Project hint** | Area-level slug from the fixed taxonomy: legal, vendor-ops, product, marketing, ops, hr, exec-team, finance, security, ceo-comms. A hint, not an assignment. |
| **Scope sentence** | One-sentence definition of what belongs in an Area or project. Fit-matching judges scope, never names. |
| **Dual system check** | Briefing section 5b: tier 1 (Personal List orphans >= 5 → system review), tier 2 (any Area Inbox >= 5 → inbox review). |
| **Fallback queue** | `.clickup-queue.md`. Captures that failed to reach ClickUp. Flushed opportunistically. |

## Statuses

Canonical set (MIGRATION.md Phase 1): `INBOX`, `ACTIVE`, `BLOCKED`, `SOMEDAY` (Active
group), `DONE` (Done group), `Complete` (ClickUp's Closed status, never set by skills).

**Case convention (load-bearing):** docs and prose write statuses uppercase; every
`clickup_filter_tasks` call passes them **lowercase** (`inbox`, `active`, `blocked`,
`someday`, `done`) because the live workspace stores lowercase names and the filter
matches case-sensitively. `clickup_create_task` / `clickup_update_task` also use
lowercase for consistency (the write API matches case-insensitively, so this is safe).
Select open tasks with an explicit `statuses` filter, never `include_closed: false`
alone (DONE stays "open" for include_closed purposes).

**Zero-count guard:** any filter call whose empty result would change behavior (dedupe
corpora, briefing universe) must, on `count: 0`, re-run without the `statuses` filter
at the same scope before trusting the empty result.

## Required-field standard

Capture is raw by design (principle 2): an INBOX task has no required fields beyond a
name. Fields are required only once a task **graduates** past clarify to ACTIVE / BLOCKED
/ SOMEDAY. A graduated task is **conforming** when all of:

| Field | Rule |
|---|---|
| Title | Non-empty. |
| Status | ACTIVE / BLOCKED / SOMEDAY (not still INBOX once filed). |
| Priority | Set: urgent / high / normal / low. ClickUp "no priority" fails. |
| Area assignment | Filed to a Technology Area list (project, workflow, or Area Inbox) or intentionally Personal List. Archived locations fail. |
| Next action | `## Next action` section present and non-empty. Load-bearing. |
| Last reviewed | "Last reviewed" custom field has a value. |
| Due date | **Conditional:** required only when priority is urgent or high; optional otherwise. |
| Assignee | Andy is an assignee. Set by the Assignment rule below at every graduation and capture path; audited by task-validate. |

Not required (never flagged): the `## Why` section.

**Enforcement model.** Two touchpoints, no others:

1. **task-clarify is the gate.** Empty next action **hard-stops** graduation (task stays
   INBOX). Every other missing required field warns visibly and proceeds (overridable).
2. **task-validate is the auditor.** On-demand, read-only sweep of the task universe
   restricted to ACTIVE / BLOCKED / SOMEDAY. It never inspects INBOX (raw is allowed to
   be raw), reports non-conforming tasks inline grouped by Area, and offers an opt-in fix
   that routes each flagged task back through task-clarify's re-clarify path.

## Assignment

Every task in the system is owned by Andy. Skills set him as an assignee at creation and
at graduation so nothing falls into ClickUp unassigned.

**Rule (authoritative): assign-if-unassigned.** When a skill creates or mutates a task,
if the task has no assignees, add Andy. If the task already has one or more assignees,
leave them alone (Andy may have delegated it; do not overwrite a deliberate assignment).

- **Andy's identity.** Use `andy_user_id` from `.clickup-config.yaml` (`75395581`). Pass
  it in the `assignees` array on `clickup_create_task` / `clickup_update_task`. The MCP
  also accepts the literal `"me"`, but the config ID is canonical and connector-agnostic;
  prefer it. If the config is unreadable, fall back to `"me"` and warn once.
- **At capture / sweep (always unassigned, so always assigned).** A freshly created task
  has no assignees, so `task-capture`, `task-sweep-gmail`, and `task-sweep-connectors`
  pass `assignees: ["75395581"]` on `clickup_create_task`. This is the one place the rule
  reduces to "always assign": there is nothing to preserve on a brand-new task. Capture
  staying raw (principle 2) is about priority, due date, and triage judgment, not
  ownership; an unowned inbox task is never desirable.
- **At graduation (clarify) and triage/review.** `task-clarify`, `task-stale-review`, and
  the briefing's inbox triage apply the assign-if-unassigned check when they write the
  task. Read the current assignees (already present in `clickup_filter_tasks` output, so
  no extra call) and only add Andy when the set is empty.
- **Fallback queue.** Queued captures carry no assignee field; on flush, the flushing
  skill (capture or a sweep) creates the task with Andy assigned per the capture rule, so
  the round-trip preserves ownership.
- **Audit.** `task-validate` treats a graduated task with Andy not among its assignees as
  non-conforming (missing assignee), and the opt-in fix routes through `task-clarify`,
  which re-applies the rule.

This rule never removes an assignee and never reassigns away from a delegate. It only
guarantees Andy is on the task.

## State files

All state lives in `/Users/andynelsen/Documents/Brian/10 Tasks/`. The plugin directory
is a read-only cache; never store state there.

| File | Written by | Read by | Purpose |
|---|---|---|---|
| `.systems.yaml` (schema 3) | system-maker | clarify, update, briefing, stale-review, system-maker | Area/project registry |
| `.clickup-config.yaml` | MIGRATION Phase 2 (once) | all ClickUp skills | `archive_list_id`, `andy_user_id`, `last_reviewed_field_name` |
| `.sweep-blacklist.yaml` | task-blacklist | task-sweep-gmail, task-sweep-connectors | Skip patterns by scope |
| `.sweep.log` | task-sweep-connectors | task-sweep-connectors (window), task-briefing (staleness offer) | Append-only audit + incremental marker |
| `.gmail-triage-state.json` | task-sweep-gmail | task-sweep-gmail (window + thread ledger), task-sweep-connectors + task-briefing (coverage check) | Incremental marker + thread-level dedupe |
| `.gmail-preferences.md` | task-sweep-gmail + manual edits | task-sweep-gmail | Classification rules, VIP list, correction log |
| `.clickup-queue.md` | task-capture, task-sweep-gmail, task-sweep-connectors | same three + task-briefing | Fallback queue |
| `.migration-manifest.txt` | migrations (once) | nobody | Rollback index |

**Write discipline for shared files** (`.clickup-queue.md` is the only multi-writer):
read the whole file, modify, write the whole file back within one skill step; never
interleave with other tool calls. Skills run sequentially within a session, so this is
sufficient; do not run two sweeps concurrently.

Retired in v4: `Documents/Brian/Inbox/preferences.md` and `triage-state.json` (moved
into `10 Tasks/` as dotfiles), `_inbox.md` task appends (file marked retired; ClickUp
owns all capture).

## Skip mechanisms

Two tiers decide what a sweep drops before it can become a task. Both count toward the
same `blacklisted` total in reports and the `.sweep.log`.

1. **Built-in ignores.** Plugin-level skip patterns hardcoded in the sweep skills, active
   on every run independent of any vault file. Reserved for automated notification mail
   that is never an action item. Current set: TrueVault Polaris Privacy Request
   notifications (subjects matching `/^\[TrueVault Polaris\]/` or
   `/(CCPA|privacy)\b.*request\b.*added to polaris/`, case-insensitive), enforced on the
   subject by task-sweep-gmail and as a description backstop by task-sweep-connectors.
   Scoped to the Polaris notification signatures, not the phrase "privacy request"
   generally, so a human email asking Andy to act on one still surfaces. Editing this set
   means editing the sweep SKILL.md files and bumping the plugin version.
2. **User blacklist.** `.sweep-blacklist.yaml`, managed by task-blacklist, matched by
   scope. User-editable at runtime, no version bump. See task-blacklist for scopes and
   match semantics.

## API and token economy

These conventions exist to cap connector calls and context size. All skills follow them.

1. **Session-scoped hierarchy cache.** `clickup_get_workspace_hierarchy` is fetched at
   most once per session. Any skill that needs it first checks whether it was already
   fetched this session and reuses the result. Invalidate only after a write that
   changes structure (folder/list creation).
2. **Field-ID memoization.** "Last reviewed" field IDs are discovered via
   `clickup_get_custom_fields` at most once per list per session. Clarifying or
   updating N tasks on one list costs one lookup, not N.
3. **Shared dedupe corpus.** The two-pass corpus (open + recently-closed, lowercase
   statuses, zero-count guard) is built once per session and shared between
   task-sweep-connectors and a delegated task-sweep-gmail run.
4. **One Gmail scan per window.** task-sweep-gmail's incremental window plus the
   coverage check in task-sweep-connectors and task-briefing means a given stretch of
   Gmail is scanned exactly once, regardless of which skill triggered it.
5. **Incremental everything.** `.sweep.log` and `.gmail-triage-state.json` are the
   window markers. Self-healing: missed runs widen the next window automatically.
6. **Subagents for oversized payloads.** Connector responses that overflow get parsed
   by parallel subagents returning strict JSON, keeping raw payloads out of the main
   context.
7. **Sane fan-out.** `clickup_get_task` detail fetches only for tasks a section
   actually needs, batched in parallel.

## Scheduling

| When | What | Scheduled task ID |
|---|---|---|
| 8:30am weekdays | task-sweep-gmail, full mode (seeds ClickUp before the briefing) | `gmail-sweep-morning` |
| 9:00am daily | task-sweep-connectors, incremental (Gmail via coverage check only) | `daily-connector-sweep` |
| 9:00am weekdays | task-briefing on request (pre-flight invokes task-sweep-gmail task-only if 8:30 didn't run) | none (user-invoked) |
| 1:00pm weekdays | task-sweep-gmail, full mode | `gmail-sweep-midday` |
| On demand | task-sweep-connectors with explicit ranges; briefing offers it when `.sweep.log` is 7+ days old | n/a |

Missed schedules self-heal: the scheduler fires missed tasks at next app launch, and
every scan's incremental window covers the full gap regardless.

## v4.4.0 changes (2026-07-01)

- **Built-in ignores** added as a plugin-level skip tier (new Skip mechanisms section).
  Hardcoded in the sweep skills, active every run independent of `.sweep-blacklist.yaml`.
  First entries: TrueVault Polaris Privacy Request notification subjects, enforced on the
  subject by task-sweep-gmail and as a description backstop by task-sweep-connectors.
- Scoped to the Polaris notification signatures (`/^\[TrueVault Polaris\]/`,
  `/(CCPA|privacy)\b.*request\b.*added to polaris/`), not the phrase "privacy request"
  generally, so a human email asking Andy to act on a privacy request still surfaces.
- Built-in drops count toward the existing `blacklisted` total; no new counter.

## v4.3.0 changes (2026-06-30)

- **Assignment added as a system-wide rule** (new Assignment section). Every task is
  owned by Andy: capture and both sweeps create tasks with him assigned; clarify, stale
  review, and the briefing's inbox triage apply assign-if-unassigned when they write.
  Identity comes from `andy_user_id` in `.clickup-config.yaml` (`75395581`).
- The rule is **assign-if-unassigned**, never overwrite: a task already assigned to
  someone (a deliberate delegation) is left alone. On a freshly created task this reduces
  to "always assign" since there is nothing to preserve.
- **Required-field standard** now lists Assignee (Andy is an assignee) as required for
  graduated tasks; task-validate audits it and the opt-in fix re-applies the rule via
  clarify. Previously assignee was explicitly not-required.
- No new state files. Uses the existing `assignees` field returned by
  `clickup_filter_tasks`, so the unassigned check costs no extra connector call.

## v4.2.2 changes (2026-06-25)

- **Slack connector details verified against the live workspace** (`portlandleather.slack.com`)
  and hardened in task-sweep-connectors. Confirmed user id `U055SAT6ZNY`, both search
  queries (`<@U055SAT6ZNY>` mentions, `to:me` DMs), the `after` Unix-timestamp filter, and
  the detailed-format fields extraction reads (`Channel`/`Message_ts`/`Permalink`).
- Searches now pin `response_format: "detailed"` (required for permalink + ts) and
  `include_context: false` (context messages default on and bloat the response). Documented
  the 20-result-per-call cap and cursor pagination, and that `after` takes seconds with no
  decimal. No behavior change to dedupe, blacklist, or task creation.
- Reconciles the v4.2.1 hand-bump (Slack section first landed in the file alongside the
  gmail-archives commit without its own SPEC/README entry).

## v4.2.0 changes (2026-06-15)

- **Slack added as a third source in task-sweep-connectors** (folded in directly, like
  Calendar and Drive; not a separate arm). Signal is narrow: channel messages that
  @-mention Andy (`U055SAT6ZNY`) plus DMs to him. Subagent extraction drops bare
  visibility mentions and his own sent messages; only real asks become tasks. Swept
  items carry `Source: <chan|dm> (slack)` and an optional `Permalink:` metadata line.
- New blacklist scopes `slack_channel` (channel name) and `slack_dm` (DM sender),
  managed by task-blacklist, enforced by the connector sweep's two existing layers.
- One-owner-per-source principle updated: Calendar + Drive + Slack belong to
  task-sweep-connectors. Slack has no dedicated state file; the existing `.sweep.log`
  incremental marker covers it.

## v4.1.0 changes (2026-06-12)

- Added the **Required-field standard** section: one authoritative definition of what
  makes a graduated task conforming, with the conditional due-date rule (required only at
  urgent/high priority).
- New **task-validate** skill: on-demand, read-only data-quality audit over the task
  universe (ACTIVE/BLOCKED/SOMEDAY only, INBOX excluded). Inline report grouped by Area;
  opt-in fix routes flagged tasks through task-clarify. No state file written.
- **task-clarify** is now the explicit enforcement gate: empty next action hard-stops
  graduation; other missing required fields warn-and-proceed.
- Added task-validate to the components table and invocation graph.

## v4.0.0 changes (2026-06-12)

- gmail-triage absorbed into the plugin as **task-sweep-gmail**. Gmail labels, reply
  drafts, and the digest are removed; tier logic survives as internal classification.
  P1/P2 emails become raw ClickUp INBOX tasks with metadata; P4 still gets marked read.
- task-sweep-connectors drops Gmail, gains the coverage gap-check, and the repo copy
  is synced to the production-hardened behavior (incremental windows, lowercase
  statuses, zero-count guard).
- Gmail state moved to `10 Tasks/` dotfiles; `_inbox.md` retired after a one-time
  import of unchecked lines (see MIGRATION.md, v4 section).
- Shared conventions (status case, caches, corpus sharing, queue discipline)
  documented here and referenced from every skill.
- Standalone copies of gmail-triage and task-sweep-connectors are obsolete: uninstall
  via Settings > Capabilities after installing plg-tasks v4.0.0.
