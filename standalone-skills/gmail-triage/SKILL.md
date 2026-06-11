---
name: gmail-triage
description: Triage Andy's Gmail inbox into priority tiers, bury marketing noise, route action items to his task tracker, and produce a short digest. Use when the user says "triage my inbox", "run inbox triage", "check my email", "process my inbox", "what's important in my inbox", "run the email agent", or when the scheduled triage task fires (9am/12pm/3pm). The skill labels mail (P1/P2/P3/P4), marks clear marketing as read, drafts replies where useful, appends P1/P2 items to the task inbox, and writes a digest as a Gmail draft. It learns Andy's preferences over time from a preferences file it reads and updates each run. Does NOT archive, trash, or send anything autonomously.
---

# Gmail Triage

Scheduled agent that sorts new inbox mail so Andy stays focused on real, work-related requests and is not distracted by marketing. It is allowed to label mail, mark clear noise as read, and create drafts. It NEVER archives, trashes, or sends on its own. It learns over time from a preferences file.

## Core principle

The single strongest signal of top priority is **a direct, work-related request made of Andy**, regardless of who sent it. Everything else is secondary. When unsure whether something is marketing or legitimate, **surface it (P2), do not bury it** — a missed real email costs more than one extra item in view.

## Prerequisites and graceful degradation

This skill needs the Gmail connector. The vault (`/Users/andynelsen/Documents/Brian`) is preferred but optional.

- **No Gmail connector:** stop and tell the user to connect Gmail. Nothing works without it.
- **Vault not mounted/accessible:** degrade gracefully. Still triage, label, and produce the digest. Skip the task-inbox writes and the preferences read/update, and note in the digest: "Vault not available this run; no tasks created and preferences not updated."

Resolve the Gmail tool names at runtime — the connector's tool prefix is session-specific. Use the tools whose logical names are `list_labels`, `search_threads`, `get_thread`, `create_label`, `label_thread`, `label_message`, and `create_draft`.

## File locations

- Preferences (read + update): `/Users/andynelsen/Documents/Brian/Inbox/preferences.md`
- State marker (read + update): `/Users/andynelsen/Documents/Brian/Inbox/triage-state.json`
- Task inbox (append P1/P2): `/Users/andynelsen/Documents/Brian/10 Tasks/_inbox.md`

If the `Inbox/` folder does not exist but the vault does, create it and seed `preferences.md` from `references/preferences-template.md` (see First-run seeding).

## Priority tiers

Four priority labels are layered on top of Andy's existing label system. Do not invent parallel labels for things he already has (receipts, system alerts, etc.) — route those to his existing sublabels and add the priority label.

| Label | Meaning | Action |
|-------|---------|--------|
| `! P1 Now` | A direct, work-related request made of Andy. Needs him today. | Label. Append task. Re-surface in every digest until he replies to the thread. |
| `! P2 Soon` | Real, human, not urgent. FYIs, cc's, routine vendor/ops back-and-forth. | Label. Append task (unless P2-to-tasks is disabled in prefs). |
| `P3 Reference` | Automated but legitimate: receipts, system alerts, reports. | Label + route to existing sublabel. No task. |
| `P4 Noise` | Marketing, newsletters, cold outreach. | Label + mark read. No task. Cold outreach that looks like a real prospect: still P4 but flag in digest. |

The leading `! ` on P1/P2 forces them to sort to the top of Gmail's label list.

## Marketing vs. legitimate — decision order

Evaluate each thread top to bottom; first match wins:

1. **VIP never-bury list** (from prefs). If sender is a VIP, it is never P4. Worst case P2.
2. **Direct address + a real ask of Andy** → legitimate. P1.
3. **Known human correspondent** (Andy has prior threads / sent mail to them) → legitimate. P2 unless it contains a direct ask (then P1).
4. **Automated-but-legitimate** (receipts, system alerts, reports from services he uses) → P3, route to existing sublabel.
5. **Bulk/marketing markers**: `list-unsubscribe` header, visible unsubscribe link, no-reply or `marketing@`/`news@`/`hello@`-style sender, heavily templated HTML → P4.
6. **Cold outreach** (first-contact sales pitch, no prior thread, generic personalization) → P4, flag as "possible prospect" in digest.
7. **Tie / genuinely unsure** → P2 (surface). Note it in the digest's borderline list.

## The run, step by step

Track this checklist each run:

```
Run Progress:
- [ ] 1. Confirm Gmail connector; check vault availability
- [ ] 2. Load preferences.md and triage-state.json (or seed on first run)
- [ ] 3. Ensure the four priority labels exist (create if missing)
- [ ] 4. Fetch new mail since last run (unread, in inbox, not already-read)
- [ ] 5. Triage each thread to a tier; apply labels; mark P4 read
- [ ] 6. Draft replies where useful
- [ ] 7. Append P1 (and P2 unless disabled) to task inbox — one task per email
- [ ] 8. Build and create the digest draft
- [ ] 9. Apply any corrections from Andy's reply to the previous digest
- [ ] 10. Update triage-state.json and preferences.md
```

### Step 4 — what counts as "new mail"

Read `last_run_iso` from `triage-state.json`. Query Gmail for: `in:inbox is:unread after:<last_run_date>`. **Never touch already-read mail** — if Andy has opened it, assume he has seen it. On the very first run (no state file), treat the most recent threads as the window.

**Backlog cap:** never triage more than **100 threads** in one run. If more match, take the 100 most recent, triage those, and note the remaining backlog in the digest.

### Step 5 — triage

Apply the decision order above. For each thread: add the priority label via `label_thread`; for P3 also add the matching existing sublabel; for P4 also mark read (remove `UNREAD`). Record each triaged thread ID in state so it is never re-triaged.

**Mixed Inbox/Trash threads:** when a thread has messages in both Inbox and Trash, `get_thread` and `label_thread` can fail with "Requested entity was not found." When that happens, fall back to `label_message` (and `unlabel_message` for mark-read) on the specific inbox message ID from the search result instead of the thread ID. Same labels, message-level call.

### Step 6 — drafts

Draft a reply only when it clearly saves Andy time (a simple acknowledgment, a scheduling confirmation, a routine answer he'd obviously send). Use `create_draft` with `replyToMessageId`. Never send. List drafted replies in the digest.

### Step 7 — task inbox

For each P1 (and P2 unless `p2_to_tasks: false` in prefs), append one line to `_inbox.md`:

```
- [P1] <one-line what they're asking> — <sender> — <gmail thread link> (triaged YYYY-MM-DD)
```

**One task per email.** Before appending, check state for `task_created: true` on that thread ID. A re-surfacing P1 must NOT create a second task. Mark `task_created: true` in state when you append.

### Step 8 — digest

Create a Gmail draft addressed to Andy, subject `Inbox Triage — <Mon D, h:mmam/pm>`. Keep it short. Use `references/digest-template.md` for the format. Sections: P1 Now (including re-surfaced unresolved P1s), P2 Soon, Drafted replies, Borderline buried (only the calls it was unsure about, not every P4). If nothing new and nothing borderline, produce an **empty digest** (a one-line draft saying "Nothing new this run").

### Step 9 — apply corrections

Look for Andy's reply to the previous digest draft (search his sent mail for a reply to the last digest subject). Parse plain-English corrections ("the Flexport one is always P1", "stop surfacing Endeavour newsletters") and apply them to this run's labeling. Then fold the lesson into `preferences.md` (step 10).

### Step 10 — update state and learning

Update `triage-state.json`: set `last_run_iso` to now, record triaged thread IDs and their `task_created` flags, and the current digest's message ID so the next run can find replies.

Update `preferences.md` from two sources:
- **Explicit (primary):** corrections from Andy's digest reply become sender rules, domain rules, or correction-log entries.
- **Behavioral (secondary, light):** if Andy starred, replied to, or archived something this skill triaged, fold it in cautiously — e.g. he archived a P2 unread → that sender trends lower. Do not over-fit on a single behavioral signal.

## Re-surfacing and completion

A P1 re-surfaces in every digest until Andy has **replied to the thread** (detectable: his address appears as sender in the thread after the triage timestamp). Reply-to-thread is the source of truth for "done." If the task-tracker status is trivially checkable and says done, honor that too, but the Gmail thread is authoritative.

## First-run seeding

On the first run (no preferences file), seed it from `references/preferences-template.md`, then populate from real history before triaging:
- Scan sent mail to list humans Andy corresponds with (these trend legitimate).
- Scan recent inbox for bulk senders (list-unsubscribe present) to pre-populate likely P4 domains.
The VIP never-bury list is pre-seeded in the template; confirm/correct via early digests.

## Schedule

Runs at 9am (or app startup), 12pm, 3pm on weekdays. The schedule is created as a separate scheduled task whose prompt is "run inbox triage" — this skill is the logic that task invokes. To (re)create the schedule, use the scheduling tool with cron `0 9,12,15 * * 1-5`.

## What this skill must never do

- Never archive, trash, or send email autonomously.
- Never touch Sent, Drafts, or Trash, or any already-read mail.
- Never bury a VIP sender as P4.
- Never create a duplicate task for a re-surfacing P1.
