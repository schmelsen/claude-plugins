# plg-log

Daily accomplishment log for the PLG Obsidian vault at `/Users/andynelsen/Documents/Brian`.

Appends structured entries to the `## Log` section of Daily Notes at
`Daily Notes/YYYY/MM/YYYY-MM-DD.md`. Entries are tagged with a fixed vocabulary
(`#log/shipped`, `#log/decision`, `#log/meeting`, `#log/people`,
`#log/unblocked`, `#log/learned`, `#log/external`) so they're queryable across
the vault at year-end.

## Skills

| Skill | Purpose |
|---|---|
| `daily-log` | Write log entries via explicit chat capture, end-of-day connector sweep, or task-completion hook. |

## Mechanisms

1. **Explicit chat capture.** Triggered by phrases like "log that...",
   "for the log:...", "log for yesterday:...". Skill picks tag(s), normalizes
   phrasing, appends entry. No confirmation step unless ambiguous.
2. **End-of-day connector sweep.** Configured separately via a scheduled task
   (`daily-log-eod-sweep`, 15:30 PT Mon-Fri). Scans Gmail, Calendar, ClickUp,
   and Drive for the day's activity; presents a draft block for review and
   edit; appends approved entries.
3. **Task-completion hook.** When a task in the `plg-tasks` plugin is marked
   `done`, prompts to log it as `#log/shipped`. Opt-out per task via
   `log_on_done: false` in frontmatter.

## File targets

- Daily Notes: `/Users/andynelsen/Documents/Brian/Daily Notes/YYYY/MM/YYYY-MM-DD.md`
- Template: `/Users/andynelsen/Documents/Brian/Templates/Daily Note.md`

The skill creates the daily note from the template if missing, and creates
the `## Log` section if missing. It is additive only: pre-existing entries
are never modified.

## Companion: plg-tasks hook

The task-completion hook (Mechanism 3) requires a matching change in
`plg-tasks:task-update` to call into `daily-log` when a task transitions to
`done`. That hook is documented inside the `daily-log` SKILL.md and must be
mirrored in the `plg-tasks` plugin separately.
