---
name: employee-profile
description: >
  Create or update an employee profile in the PLG Obsidian vault at /Users/andynelsen/Documents/Brian.
  Use this skill whenever the user wants to add a new employee record, update an existing profile,
  or asks you to pull in information about a team member from Gmail, Google Drive, or ClickUp.
  Trigger on phrases like "add an employee", "create an employee profile", "update the profile for X",
  "log a 1:1 with X", "add a note about X", or any request involving employee records in the vault.
  Always use this skill — don't improvise the employee profile format.
---

# Employee Profile Skill

This skill manages employee profiles in the PLG Obsidian vault. It has two modes:

- **create** — build a new employee directory, profile document, and seed it with data from connected sources
- **update** — search for new information since the last automated update and append it to an existing profile

## Vault details

- Vault root: `/Users/andynelsen/Documents/Brian`
- Employee directory: `30 Areas/People/`
- Employee index: `30 Areas/People/_People.md`
- Profile template: `Templates/Employee.md`

---

## Mode: CREATE

Use this mode when the employee does not yet have a profile in the vault.

### Step 1 — Determine name and directory slug

Convert the employee's name to a directory slug: lowercase, spaces to hyphens, strip diacriticals.
Examples: "Jane Smith" → `jane-smith`, "José Ramírez" → `jose-ramirez`

### Step 2 — Create the directory and profile file

Create: `30 Areas/People/<slug>/Name.md`

Use the template at `Templates/Employee.md` as the starting structure. Set frontmatter fields:

```yaml
---
created: <today's date YYYY-MM-DD>
status: active
type: employee
tags: [employee]
department: <department if known>
title: <job title if known>
reports_to: <manager name if known>
last_automated_update: <current datetime ISO 8601, e.g. 2026-05-18T14:32:00Z>
---
```

The `last_automated_update` field tells future update runs where to start their search window.

### Step 3 — Search connected sources for information

Search all three sources in parallel using the employee's name and email as search terms.

**Gmail** (`search_threads` tool):
- Query: `from:<employee_email> OR to:<employee_email>`
- Also try the employee's name as a keyword
- Retrieve full thread content for substantive threads
- Extract: 1:1 notes, action items, project updates, accomplishments, any issues raised

**Google Drive** (`search_files` tool):
- Search for the employee's name
- Look for performance reviews, 1:1 docs, project docs, presentations
- Note file names and Drive links

**ClickUp** (`clickup_search` tool):
- Search for the employee's name
- Look for tasks assigned to or created by this person
- Extract open action items, completed milestones, blockers

### Step 4 — Populate the profile

Fill in every field you found data for. Leave fields blank rather than inventing data.

**Full Name / Title / Department / Reports To**: from HR records, email signatures, or ClickUp  
**Contact**: email, phone from signatures; Slack handle if mentioned  
**Responsibilities**: synthesize from job title, email context, and ClickUp tasks — what does this person own?  
**Current Priorities**: populate from active ClickUp tasks and recent email context. Status should be a short phrase: `On track`, `Blocked`, `In progress`, `At risk`, `Done`  
**Open Questions**: anything unresolved you need to follow up on with this person  
**Log**: reverse-chronological list of notable interactions — 1:1s, reviews, key accomplishments, escalations, project events. Format: `- YYYY-MM-DD: [summary]`. Most recent at top. One entry per meaningful event.

Always include a "Data sources" line at the top of an optional Notes section:
`_Data sources: Gmail (searched), Google Drive (searched), ClickUp (not enabled — skipped)_`

### Step 5 — Add to employee index

Append to `30 Areas/People/_People.md` under `## Index`:

```
- [[<slug>/Name|Name]] — <title>, <department>
```

---

## Mode: UPDATE

Use this mode when an employee profile already exists and you want to pull in new information.

### Step 1 — Read the existing profile

Read `30 Areas/People/<slug>/Name.md`. Find the `last_automated_update` frontmatter field. Only pull content *after* this date.

If `last_automated_update` is missing, search all time and add the field once done.

### Step 2 — Search connected sources for new content

Same three sources as CREATE, filtered to content after `last_automated_update`.

**Gmail**: use `after:YYYY/MM/DD` in the query  
**Google Drive**: filter by file modification date  
**ClickUp**: filter tasks/comments updated after the cutoff

### Step 3 — Determine what's new

- New accomplishments or milestones → prepend to Log
- Priority status changes → update Current Priorities table
- New open questions → prepend to Open Questions
- New contact info → update Contact section
- New responsibilities context → update Responsibilities if materially different

If nothing new was found, say so and do not modify the file.

### Step 4 — Update the profile

Edit the existing file in place:
- Prepend new Log entries (reverse chron — most recent at top)
- Update Current Priorities table to reflect current state
- Add any new open questions
- Update `last_automated_update` in frontmatter to current datetime

### Step 5 — Confirm

Report what was found and what was added. If nothing was new, confirm that too.

---

## Profile format reference

Every employee profile must contain these sections, in this order:

```markdown
---
created: YYYY-MM-DD
status: active
type: employee
tags: [employee]
department:
title:
reports_to:
last_automated_update: YYYY-MM-DDTHH:MM:SSZ
---

# Name

**Full Name:** [legal name]
**Title:** [job title]
**Department:** [team or department]
**Reports To:** [manager name]

## Contact

| Field | Value |
|-------|-------|
| Email | |
| Phone | |
| Location / Office | |
| Slack / Chat | |

## Responsibilities

[paragraph summary of what this person owns]

## Current Priorities

| Priority | Status |
|----------|--------|
| [priority description] | On track |
| [priority description] | Blocked |

## Open Questions

- [question to ask at next 1:1]

## Log

<!-- Reverse chronological — most recent entry at the top -->
- YYYY-MM-DD: [most recent event]
- YYYY-MM-DD: [earlier event]
- YYYY-MM-DD: employee record created
```

---

## Connector availability

This skill requires the following connectors:
- **Gmail** — for email and 1:1 thread search
- **Google Drive** — for performance docs, 1:1 notes, project files
- **ClickUp** — for task and project search

If a connector is not available, note which sources were skipped. Do not fail silently — always tell the user what was and wasn't searched.

---

## Tips

- The Log is the historical record. Current Priorities and Open Questions reflect the *current* state — don't leave resolved items there.
- If a priority is Done, remove it from Current Priorities and log it as an accomplishment in the Log.
- If a question in Open Questions gets answered, remove it and add a Log entry summarizing the answer.
- One Log entry per meaningful event — don't create a separate entry for every message in a thread.
- Always note data sources in a Notes section so future readers know what was searched at creation/update time.
- When reading email signatures, extract phone numbers and titles — they're often not in the To/From headers.
