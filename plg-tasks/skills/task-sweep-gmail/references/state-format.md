# State File Format

`.gmail-triage-state.json` lives at
`/Users/andynelsen/Documents/Brian/10 Tasks/.gmail-triage-state.json`. It is the
incremental-window marker and the thread-level dedupe ledger.

```json
{
  "last_run_iso": "2026-06-12T13:00:00-07:00",
  "threads": {
    "<threadId>": {
      "tier": "P1",
      "triaged_iso": "2026-06-12T13:00:00-07:00",
      "task_created": true
    }
  }
}
```

Rules:
- A thread already present in `threads` is never re-triaged.
- `task_created: true` blocks a second task for that thread, ever.
- Prune threads older than ~60 days to keep the file small.
- Both full and task-only modes update this file; preferences update is full-mode only.

History: pre-v4 this file lived at `Documents/Brian/Inbox/triage-state.json` and
carried `last_digest_message_id` and `resolved` fields for the digest/re-surfacing
loop, both retired in v4 (ClickUp owns the action item lifecycle after capture).
