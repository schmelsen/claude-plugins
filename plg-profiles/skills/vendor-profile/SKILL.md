---
name: vendor-profile
description: >
  Create or update a vendor profile in the PLG Obsidian vault at /Users/andynelsen/Documents/Brian.
  Use this skill whenever the user wants to add a new vendor, update an existing vendor record,
  or asks you to pull in information about a vendor from Gmail, Google Drive, or ClickUp.
  Trigger on phrases like "add a vendor", "create a vendor profile", "update the vendor profile for X",
  "sync vendor info", "refresh vendor data", or any request involving vendor records in the vault.
  Always use this skill — don't improvise the vendor profile format.
---

# Vendor Profile Skill

This skill manages vendor profiles in the PLG Obsidian vault. It has two modes:

- **create** — build a new vendor directory, profile document, and seed it with data from connected sources
- **update** — search for new information since the last automated update and append it to an existing profile

## Vault details

- Vault root: `/Users/andynelsen/Documents/Brian`
- Vendor directory: `30 Areas/Vendors/`
- Vendor index: `30 Areas/Vendors/_Vendors.md`
- Profile template: `Templates/Vendor.md`

---

## Mode: CREATE

Use this mode when the vendor does not yet have a profile in the vault.

### Step 1 — Determine vendor name and directory slug

Convert the vendor's name to a directory slug: lowercase, spaces to hyphens, strip diacriticals.
Examples: "Blue Ally" → `blue-ally`, "Ñoño & Co." → `nono-co`, "Bounteous" → `bounteous`

### Step 2 — Create the directory and profile file

Create: `30 Areas/Vendors/<slug>/VendorName.md`

Use the template at `Templates/Vendor.md` as the starting structure. Set frontmatter fields:

```yaml
---
created: <today's date YYYY-MM-DD>
status: active
type: vendor
tags: [vendor]
category:
contract_renewal:
last_automated_update: <current datetime in ISO 8601, e.g. 2026-05-15T14:32:00Z>
---
```

The `last_automated_update` field is critical — it tells future update runs where to start their search window.

### Step 3 — Search connected sources for vendor information

Search all three sources in parallel. Use the vendor name and any known domain as search terms.

**Gmail** (`search_threads` tool):
- Query: `from:<vendor_domain> OR to:<vendor_domain>`
- Also try the vendor name as a keyword if the domain isn't known yet
- Retrieve full thread content for any substantive threads (not just snippets)
- Extract: contacts (names, titles, emails, phones from signatures), open issues/action items, contract references, key dates

**Google Drive** (`search_files` tool):
- Search for the vendor name
- Look for contracts, proposals, SOWs, invoices, NDAs
- Note file names and Drive links for the Contracts section

**ClickUp** (`clickup_search` tool):
- Search for the vendor name
- Look for tasks, tickets, or projects referencing this vendor
- Extract any open action items or issues

### Step 4 — Populate the profile

Fill in every field you found data for. Leave fields blank rather than inventing data.

**Company Name**: full legal name if found, otherwise the common name  
**Domain**: top-level URL  
**Primary Contact**: the person who is your main day-to-day point of contact  
**Other Contacts**: everyone else encountered across all sources  
**Open Issues & Tasks**: anything unresolved — unanswered emails, pending proposals, open ClickUp tasks  
**Contracts**: links to Drive files or notes about signed agreements  
**Key Dates**: populate from contract terms and any known project milestones. Always calculate and include the termination notice deadline if the contract specifies a notice period (e.g. a 60-day notice clause on a Dec 31 renewal means the notify-by date is Nov 1). Leave rows blank rather than omitting the table.  
**Notes**: context that doesn't fit elsewhere — what they do, how the relationship started, key facts. Always include a "Data sources" line at the top of Notes listing which connectors were searched and which (if any) were skipped due to not being enabled. Example: `_Data sources: Gmail (searched), Google Drive (not enabled — skipped), ClickUp (not enabled — skipped)_`  
**Log**: reverse-chronological list of all interactions found. Format: `- YYYY-MM-DD: [summary]`. Most recent at top. One entry per significant interaction (email thread, meeting, invoice, contract event).

### Step 5 — Add to vendor index

Append to `30 Areas/Vendors/_Vendors.md` under `## Index`:

```
- [[<slug>/VendorName|VendorName]]
```

---

## Mode: UPDATE

Use this mode when a vendor profile already exists and you want to pull in new information.

### Step 1 — Read the existing profile

Read `30 Areas/Vendors/<slug>/VendorName.md`. Find the `last_automated_update` frontmatter field. This is your search cutoff — you only want content *after* this date.

If `last_automated_update` is missing from the frontmatter, search all time and add the field once the update is complete.

### Step 2 — Search connected sources for new content

Search the same three sources as in CREATE mode, but filter to content after `last_automated_update`.

**Gmail**: use `after:YYYY/MM/DD` in the query, e.g. `from:bounteous.com after:2026/01/19`  
**Google Drive**: check `last_modified` or creation date on files; include only files newer than the cutoff  
**ClickUp**: search for tasks/comments updated after the cutoff date

### Step 3 — Determine what's new

Compare what you found against the existing profile:
- New contacts not already listed → add to Other Contacts (or promote to Primary if appropriate)
- New open issues or tasks → prepend to Open Issues & Tasks
- New contract documents → add to Contracts
- New interactions → add as new Log entries

If nothing new was found, say so and do not modify the file.

### Step 4 — Update the profile

Edit the existing file in place:
- Prepend new Log entries (they go at the top of the Log section — reverse chron)
- Add any new contacts, issues, or contract references
- Update `last_automated_update` in the frontmatter to the current datetime

### Step 5 — Confirm

Report back what was found and what was added. If nothing was new, confirm that too.

---

## Profile format reference

Every vendor profile must contain these sections, in this order:

```markdown
---
created: YYYY-MM-DD
status: active
type: vendor
tags: [vendor]
category:
contract_renewal:
last_automated_update: YYYY-MM-DDTHH:MM:SSZ
---

# Vendor Name

**Company Name:** [full legal name]
**Domain:** [https://...]

## Primary Contact

| Field | Value |
|-------|-------|
| Name | |
| Job Title | |
| Email | |
| Phone | |

## Other Contacts

| Name | Job Title | Email | Phone |
|------|-----------|-------|-------|

## Open Issues & Tasks

- [most urgent / most recent first]

## Contracts

- [links or descriptions of signed agreements]

## Key Dates

| Date | Event |
|------|-------|
| YYYY-MM-DD | Contract effective date |
| YYYY-MM-DD | Contract renewal / expiration date |
| YYYY-MM-DD | Termination notice deadline (e.g. 60-day notice clause → must notify by this date to exit at renewal) |
| YYYY-MM-DD | [project milestone, launch date, payment date, etc.] |

## Notes

_Data sources: Gmail (searched), Google Drive (searched), ClickUp (skipped — not enabled)_

[context, background, how relationship started]

## Log

<!-- Reverse chronological — most recent entry at the top -->
- YYYY-MM-DD: [most recent interaction]
- YYYY-MM-DD: [earlier interaction]
- YYYY-MM-DD: vendor record created
```

---

## Connector availability

This skill requires the following connectors to be enabled in chat:
- **Gmail** — for email search
- **Google Drive** — for file/contract search
- **ClickUp** — for task/issue search

If a connector is not available, note which sources were skipped and proceed with what's available. Do not fail silently — always tell the user what was and wasn't searched.

---

## Tips

- When extracting contacts from Gmail, always check email signatures — they contain titles, phone numbers, and locations that aren't in the To/From headers.
- A single email thread can contain multiple contacts. Read full thread content for substantive threads, not just snippets.
- For the Log, one entry per meaningful interaction is enough. Don't create a separate entry for each individual message in a back-and-forth — summarize the thread as a single event.
- Open Issues should reflect the current state of the relationship, not just a transcript of history. If an issue was raised and then resolved, it doesn't belong in Open Issues (it belongs in the Log).
- If Google Drive or ClickUp returns no results, that's a valid finding — note it in the profile Notes as "No Drive files found" or "No ClickUp tasks found" rather than leaving the section blank.
- Always record which sources were searched at the top of the Notes section, even if all three were available. This makes it clear to anyone reading the profile what was and wasn't checked at creation/update time.
