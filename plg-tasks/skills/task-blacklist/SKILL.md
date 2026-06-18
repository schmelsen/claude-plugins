---
name: task-blacklist
description: >
  Add, remove, or list patterns in the sweep blacklist at
  /Users/andynelsen/Documents/Brian/10 Tasks/.sweep-blacklist.yaml. The blacklist tells
  the task-sweep-connectors skill which subjects, senders, titles, or topics to skip when
  scanning Andy's connected sources for open tasks. Trigger on phrases like "ignore emails
  about X", "stop ignoring X", "blacklist X", "unblacklist X", "skip X when sweeping",
  "don't pull X into my inbox", "show me the sweep blacklist", "what am I ignoring", or
  any similar variant. Pair with the task-sweep-connectors skill, which reads this file.
---

# Task Blacklist Skill

Manage the persistent list of patterns the sweep skips. "Ignore emails about PhishLabs incident approvals" adds an entry; "stop ignoring PhishLabs" removes it; "show me the blacklist" lists it.

This file is plugin config, not task state. It stays local even though tasks live in ClickUp.

## File details

- Blacklist file: `/Users/andynelsen/Documents/Brian/10 Tasks/.sweep-blacklist.yaml`
- Consumed by: `task-sweep-connectors` (see that skill for match semantics)
- ClickUp tool prefix (for the active-task warning check): `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`; task universe = Personal List `901103548796` plus Technology space `90114184448`

## File schema

```yaml
entries:
  - pattern: PhishLabs incident
    scope: gmail_subject
    reason: |
      Andy is copied for visibility but is not the approver.
    added: 2026-05-22
```

Valid scopes:

- `gmail_subject`
- `gmail_sender`
- `calendar_title`
- `drive_title`
- `slack_channel` (Slack channel name a mention/message came from, e.g. `#random`)
- `slack_dm` (Slack DM sender: display name or user ID)
- `clickup_name` (legacy; retained for compatibility but unused since v1.0.0, when ClickUp stopped being a sweep source)
- `bullet_text` (backstop on extracted item text)
- `any` (apply at every layer)

Pattern is a case-insensitive substring by default, or a regex if wrapped in `/slashes/`.

## Modes

### Mode 1: Add an entry

Triggered by "ignore emails about X", "blacklist X", "skip emails from Y", etc.

1. Parse out the **pattern**, **scope**, and **reason**.
2. If ambiguous, ask ONE clarifying question. Common cases:
   - "ignore emails about PhishLabs" → scope `gmail_subject`, pattern `PhishLabs`, confirm reason
   - "ignore PhishLabs" without "emails" → ask: "Across all sources, or just Gmail subject lines?"
   - "ignore everything from noreply@vendor.com" → scope `gmail_sender`
3. Read the current file. If missing, create it from the template below.
4. Duplicate check: same `pattern` + `scope` exists → "already blacklisted, nothing to do."
5. Append under `entries:` with `added: <today>`. Keep the comment header intact.
6. Confirm: "Blacklisted `<pattern>` on `<scope>`. The next sweep will skip matching items."

If the user asks to blacklist ClickUp items, explain that ClickUp is no longer swept, so there's nothing to skip; offer `bullet_text` or `any` if they're really after a topic.

### Mode 2: Remove an entry

Triggered by "stop ignoring X", "unblacklist X", etc.

1. Case-insensitive substring match of the user's text against each `pattern`. Exactly one match → remove. Multiple → list with numbers, ask which.
2. None → "no matching entry. Run 'show my blacklist' to see what's there." Don't guess.
3. Confirm: "Removed `<pattern>`. Next sweep will surface matching items again."

### Mode 3: List entries

Triggered by "show the blacklist", "what am I ignoring", etc.

1. Missing file or empty `entries` → "Blacklist is empty."
2. Otherwise render terse, grouped by scope, with added dates and reasons. Informational only, no question.

## Template for a new file

```yaml
# Sweep blacklist
#
# Patterns here are used by the task-sweep-connectors skill to drop noise
# before it ever lands in the ClickUp inbox. The task-blacklist skill manages
# this file.
#
# Match mode:
#   - Plain strings: case-insensitive substring match.
#   - Patterns wrapped in /slashes/: Python regex (re.IGNORECASE).
#
# Each entry has:
#   pattern: the string or /regex/ to match
#   scope: one of [gmail_subject, gmail_sender, calendar_title, drive_title,
#                  slack_channel, slack_dm, clickup_name, bullet_text, any]
#          clickup_name is legacy (ClickUp is no longer a sweep source).
#   reason: why this is ignored (so future-you knows whether it still applies)
#   added: ISO date the entry was added

entries: []
```

## Scope inference rules

- "ignore **emails about** X" → `gmail_subject`
- "ignore **emails from** X" or X contains @/domain → `gmail_sender`
- "ignore the **X meeting**" or "X **invite**" → `calendar_title`
- "ignore **notes from** X" or "X **doc**" → `drive_title`
- "ignore the **#X channel**" or "X **Slack channel**" → `slack_channel`
- "ignore **Slack DMs from** X" or "**DMs from** X" → `slack_dm`
- "ignore **anything about** X" / "X **everywhere**" → `any`
- No qualifier → ask.

Always confirm the inferred scope in the success message.

## Behavior rules

- One question maximum per add. Infer when possible, confirm in the response.
- Never use em-dashes in prose. YAML reasons are user-supplied, leave as written.
- This skill writes the file; it never runs the sweep.
- User-supplied regex (slashes, character classes): preserve as-is. Unsure → ask.

## Edge cases

- Pattern matches a current open ClickUp task name (check via `clickup_filter_tasks` over the task universe with `statuses: ["inbox", "active", "blocked", "someday"]`, lowercase per the SPEC.md status convention): warn before adding. "Heads up, `<pattern>` matches your open task '<name>'. Future sweeps will skip similar items. Proceed?"
- Same pattern, different scope: allowed.
- "Ignore everything from X" where X is a real colleague: trust the user; the list command makes audits easy.
- YAML won't parse after hand-editing: show the parse error plainly, don't repair silently. Offer to back up as `.sweep-blacklist.yaml.broken-<date>` and start fresh.
