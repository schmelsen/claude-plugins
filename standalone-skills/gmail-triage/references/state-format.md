# State File Format

`triage-state.json` lives at `/Users/andynelsen/Documents/Brian/Inbox/triage-state.json`. It prevents re-triage, prevents duplicate tasks, and lets the next run find the previous digest to read corrections.

```json
{
  "last_run_iso": "2026-06-09T12:00:00-07:00",
  "last_digest_message_id": "1923abf...",
  "threads": {
    "<threadId>": {
      "tier": "P1",
      "triaged_iso": "2026-06-09T12:00:00-07:00",
      "task_created": true,
      "resolved": false
    }
  }
}
```

Rules:
- A thread already present in `threads` is never re-triaged.
- `task_created: true` blocks a second task even when a P1 re-surfaces.
- `resolved` flips to true once Andy has replied to the thread (his address sends into it after `triaged_iso`); resolved P1s stop re-surfacing.
- Prune threads older than ~60 days to keep the file small.
