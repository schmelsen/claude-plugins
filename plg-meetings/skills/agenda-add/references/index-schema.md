# Index File Schema

File path in Drive: `/Meeting Agendas/.index.json`

Single JSON file. The dot prefix keeps it visually de-emphasized in the Drive folder view. Maintains the binding between calendar events and agenda docs.

## Why it exists

- For meetings the user does not own: the calendar event's description cannot be edited by an attendee, so the agenda doc URL can't live there. The index is the only persistent binding.
- For meetings the user does own: redundant with the event description, but functions as a fast cache (avoids re-scanning the event description on every interaction).

## Schema

```json
{
  "version": 1,
  "updated_at": "2026-05-22T14:32:00Z",
  "bindings": [
    {
      "event_id": "abc123_20260525T160000Z",
      "series_id": "abc123",
      "doc_id": "1xYzABCdef...",
      "doc_url": "https://docs.google.com/document/d/1xYzABCdef.../edit",
      "doc_name": "Ops Sync - Agenda",
      "meeting_name": "Ops Sync",
      "is_recurring": true,
      "is_owner": true,
      "last_updated": "2026-05-22T14:32:00Z"
    }
  ]
}
```

## Field definitions

- `version`: schema version. Currently `1`. Increment if breaking changes are made.
- `updated_at`: ISO 8601 timestamp of the last write to this file.
- `bindings`: array of binding records, one per agenda doc.

### Binding record fields

- `event_id`: Google Calendar event identifier. For recurring series, this is the instance ID of the most-recently-bound occurrence. Used as a fallback lookup key.
- `series_id`: Google Calendar series identifier (the recurring event's root ID). Present only for recurring meetings. This is the primary key for recurring docs: one binding per series, persistent across instances.
- `doc_id`: Google Drive file ID for the agenda doc. Primary identifier for the doc.
- `doc_url`: full Drive URL. Convenience field for confirmation messages.
- `doc_name`: current filename. Refreshed on lookup since the user may rename it.
- `meeting_name`: meeting title at time of binding. Refreshed on lookup if the calendar event title changes.
- `is_recurring`: boolean. Determines naming convention and whether archival logic applies.
- `is_owner`: boolean. Re-evaluated on every interaction. If it flips from `false` to `true`, the next operation should paste the doc URL into the event description.
- `last_updated`: ISO 8601 timestamp of the last interaction with this binding.

## Lookup keys

- Recurring meetings: match by `series_id` (preferred) or `event_id` (fallback).
- One-off meetings: match by `event_id`.

## Operations

### Read

On every skill invocation that needs a doc-to-event binding, read `.index.json` first. If the file is missing, treat as empty and proceed (the file gets created on first write).

### Write

After any operation that creates a new doc or refreshes a binding:

1. Read the current file
2. Find or insert the binding for the current event
3. Update `last_updated` on the binding
4. Update `updated_at` at the top level
5. Write the full file back

Atomic write: if Drive supports an "overwrite" operation, use it. If not, write to a temp file and rename.

### Rebuild

If the index file is missing or fails to parse:

1. List files in `/Meeting Agendas/`
2. For each file matching the naming convention, attempt to bind it to a calendar event by name + date
3. Write the rebuilt index

This is best-effort recovery, not a routine operation. Surface it to the user: "Index file was missing or invalid, I rebuilt it from the folder contents. Verify the bindings look right."

## Stale entry cleanup

When a lookup returns a 404 from Drive (doc was deleted), remove the corresponding binding from the index on the next write. Do not run cleanup proactively.
