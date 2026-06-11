# PLG Plugins

Source of truth for Andy's custom Claude plugins and skills. The copies installed in Cowork/Claude Code are read-only caches; edit here, commit, then reinstall to deploy changes.

## Layout

```
.claude-plugin/marketplace.json   marketplace manifest (registry name: plg)
plg-tasks/                        ClickUp task management (8 skills)
plg-log/                          daily-log skill
plg-profiles/                     employee-profile, vendor-profile skills
plg-meetings/                     agenda-add skill
standalone-skills/gmail-triage/   installed as a standalone skill, not via a plugin
```

Each plugin directory follows the standard layout: `.claude-plugin/plugin.json` plus `skills/<name>/SKILL.md` with optional `references/` and `evals/`.

## Update workflow

1. Edit skill or plugin files here.
2. Bump the version in the plugin's `.claude-plugin/plugin.json`.
3. Commit.
4. Reinstall the plugin (marketplace install from this repo, or package and install the directory through Settings > Capabilities). Installed caches never pick up edits automatically.

gmail-triage is not in the marketplace manifest. To deploy changes to it, zip the directory as a `.skill` file and reinstall it as a standalone skill, or fold it into a plugin later.

## Notes

- 2026-06-11: migrated plugin sources out of installed caches into this repo. Standalone daily-log and employee-profile skills were byte-identical to the plugin copies and were not duplicated here. The standalone vendor-profile skill was older than the plg-profiles copy (missing the Key Dates feature); the plugin copy is canonical. Consider uninstalling the standalone daily-log, employee-profile, vendor-profile skills to remove the duplication.
