---
name: task-capture
description: >
  Create a raw task in ClickUp: a task with status INBOX in Andy's "Personal List"
  (list id 901103548796). Use this skill whenever the user wants to capture a task, dump
  an idea, or quickly note something to do later. Trigger on phrases like "add a task",
  "remind me to", "capture this", "I need to remember to", "put this in my inbox", "task
  idea", "add to inbox", or any variant. The skill is intentionally low-friction. Do not
  interrogate the user. If the user gives a fully-formed task (with priority or due date),
  still capture it as INBOX rather than triaging it; the user can clarify it later via
  task-clarify.
---

# Task Capture Skill

Create a single INBOX task in the Personal List. No clarification, no triage. The whole point of this skill is zero friction.

## Backend constants

- ClickUp tool prefix: `mcp__308e1c10-6390-455b-8516-d058aea4b668__clickup_*`
- Personal List: `901103548796`
- Andy's ClickUp user ID: `75395581` (`andy_user_id` in `.clickup-config.yaml`; used for the SPEC.md Assignment rule)
- Fallback queue file: `/Users/andynelsen/Documents/Brian/10 Tasks/.clickup-queue.md`

## Behavior

### Step 1: Extract the task text

Strip the imperative wrapper from the user's request. Examples:

- "add a task: figure out the Q3 vendor renewal thing" → `figure out the Q3 vendor renewal thing`
- "remind me to follow up with Brian on the warehouse hire" → `follow up with Brian on the warehouse hire`

Preserve the user's wording. Do not rephrase, summarize, or "improve" the text. The inbox is theirs.

### Step 2: Create the task

Call `clickup_create_task`:

- `list_id`: `901103548796`
- `name`: the extracted text, verbatim
- `status`: `INBOX`
- `assignees`: `["75395581"]` (Andy). Per the SPEC.md Assignment rule every task is owned
  by Andy; a brand-new task is always unassigned, so capture always assigns him. Config
  unreadable: pass `["me"]`.

Nothing else. No priority, no due date, no description, even if the user hinted at them. Those get set at clarify time. Assignment is the one exception: ownership is set at capture, never left blank (see SPEC.md Assignment). (Exception: if the user explicitly says "create a full task" or "clarify this now", hand off to the `task-clarify` skill instead.)

If creation fails because `INBOX` is not a valid status on the list, the one-time setup from MIGRATION.md hasn't been done. Tell the user exactly that and stop. Do not create the task with a default status; it would be invisible to triage.

### Step 3: Flush the fallback queue (opportunistic)

If `.clickup-queue.md` exists and has unflushed lines (`- [ ] ...`), create an INBOX task for each, then flip each flushed line to `- [x]`. Mention it: "Also flushed N queued captures from the fallback file."

Queue line format (also written by task-sweep-connectors):

```
- [ ] YYYY-MM-DD HH:MM — <text> [<project-hint>]
```

The trailing `[<project-hint>]` is optional. Flush rules:

- `name`: the text, minus the timestamp prefix and the trailing bracket hint.
- `status`: `INBOX`.
- `assignees`: `["75395581"]` (Andy), same as a direct capture.
- `description`: `Source: fallback queue`, then `Source date: <line's date>` (preserves inbox aging across the outage), then `Project hint: <hint>` if the brackets were present.

Skip silently if the file is missing or empty.

### Step 4: Confirm

One line: "Captured." Or "Captured N items." Do not show the task URL, do not ask follow-up questions, do not summarize. The user will triage later.

## Failure handling

Capture must never lose an idea.

1. If `clickup_create_task` errors or times out ("server isn't responding"), retry once.
2. If the retry also fails, append to the fallback queue file:

   ```
   - [ ] YYYY-MM-DD HH:MM — <task text>
   ```

   Use `date "+%Y-%m-%d %H:%M"` via bash for the timestamp. Create the file with a one-line header (`# ClickUp capture fallback queue`) if missing. Then tell the user: "ClickUp is unreachable. Queued locally; it'll flush on the next capture or sweep."

The em-dash in the queue line is a structural delimiter, not prose. Everywhere else, never use em-dashes.

## Multiple captures in one message

Create one task per item. If some succeed and some fail, queue only the failures.

## Edge cases

- User includes a priority hint ("P1 task: ...") or due date ("by Friday, ..."): keep the hint text inside the task name verbatim. Clarify reads it later.
- User asks to capture something that is clearly already a task they mentioned earlier in the conversation: still capture. Dedupe is the sweep's and triage's job, not capture's.
