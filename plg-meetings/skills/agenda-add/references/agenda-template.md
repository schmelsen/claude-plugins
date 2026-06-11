# Agenda Doc Templates

These are the exact initial contents to write when creating a new agenda doc. Read the file, fill in the bracketed placeholders, write to Drive.

## Recurring meeting template

Filename: `[Meeting Name] - Agenda`

```
[Meeting Name]
Recurring meeting

Next occurrence: [YYYY-MM-DD HH:MM TZ]
Calendar link: [https://calendar.google.com/event?eid=...]

─────────────────────────────────────

## Agenda

(empty)

─────────────────────────────────────

## Archive

(empty)
```

The "(empty)" placeholder text gets removed the first time an item is added or the first time content is archived. It is purely a visual cue for a freshly created doc.

## One-off meeting template

Filename: `[Meeting Name] - YYYY-MM-DD`

```
[Meeting Name]
One-off meeting on [YYYY-MM-DD HH:MM TZ]

Calendar link: [https://calendar.google.com/event?eid=...]

─────────────────────────────────────

## Agenda

(empty)
```

No "Next occurrence" line and no `## Archive` section.

## Item format

Inside the `## Agenda` section (or under a theme sub-section if regrouping is active):

```
- [title text] (captured YYYY-MM-DD HH:MM)
  Context: [context text]
```

- The capture timestamp is required on every item.
- The `Context:` line is omitted entirely (no empty line, no placeholder) when there is no context.
- Indent the context line with 2 spaces to keep it under the bullet visually.
- Post-meeting additions get ` (added post-meeting)` appended after the timestamp parenthetical:
  ```
  - shipping audit followup (captured 2026-05-23 11:42) (added post-meeting)
  ```

## Theme sub-section format

When item count >= 4, items are organized under themed sub-headings:

```
## Agenda

### Hiring & Headcount
- Warehouse hire status (captured 2026-05-22 09:14)
- Ops manager onboarding plan (captured 2026-05-22 14:02)

### Q3 Budget
- Acme vendor pricing (captured 2026-05-21 16:45)
  Context: especially the bad invoice from last month

### Operational Issues
- Shipping rate audit followup (captured 2026-05-20 10:30)
```

- 2 to 5 sub-sections max.
- Theme names are 1-4 words, content-derived, no fixed taxonomy.
- Themes are recomputed on every add. Free to rename or restructure as content evolves.

## Archive entry format

When archiving a recurring meeting's agenda:

```
## Archive

### 2026-05-18
### Hiring & Headcount
- Warehouse hire status (captured 2026-05-15 10:00)

### Q3 Budget
- Acme renewal (captured 2026-05-16 14:30)

### 2026-05-11
- single item from a sparse week (captured 2026-05-10 09:00)
```

- Most recent dated subheading at the top, under the `## Archive` heading.
- The dated `### YYYY-MM-DD` subheading uses the previous meeting's date (the meeting that just passed).
- The original sub-section structure (or flat list) is preserved verbatim inside each dated archive entry.
- Capture timestamps on items are preserved as-is during archival; they are not rewritten.
