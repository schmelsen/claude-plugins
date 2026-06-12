# Gmail Sweep Preferences

Read at the start of every task-sweep-gmail run and updated over time. Edit directly
any time; the skill also appends from corrections Andy gives in chat.

## Settings

```yaml
p2_to_tasks: true        # set false to keep P2 emails out of ClickUp (P1 only)
backlog_cap: 100         # max threads triaged in one run
surface_on_tie: true     # when unsure, P2 (task candidate) rather than P4 (bury)
```

## VIP never-bury list

These senders are never P4 and never marked read. Worst case P2. Match on name or
known email address.

- MacCoy Merkley
- Lindsay Kidd
- Paul Johnson
- Benjamin Williams
- Peter Crosby
- Morgan Becker
- Curtis Matsko

## Sender rules

Explicit verdicts. Format: `<sender or domain> → <tier or rule>`. Newest at top.

<!-- e.g. flexport.com → P1 when about shipments; P3 for automated tracking -->

## Domain / pattern rules

Learned generalizations about bulk senders, newsletters, and patterns.

<!-- e.g. *@news.* → P4 unless direct address -->

## Correction log

Every time Andy overrules a classification, record it: date, what happened, the lesson.

<!-- 2026-06-09 — buried an Endeavour message as P4, was important → Endeavour is VIP context, surface as P2 minimum -->
