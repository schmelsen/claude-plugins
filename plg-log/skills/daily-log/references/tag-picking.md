# Tag Picking Guide

Load this when uncertain about which tag fits a log entry. The seven tags are fixed; do not invent new ones.

## The tags

### `#log/shipped`

Use when something concrete got delivered, finished, or closed out. The defining test: is there an artifact, a "done" state, or a clear handoff?

- Shipped a release
- Closed a deal
- Finished a project phase
- Delivered a report or deliverable
- Wrapped onboarding
- Completed a migration

Not for: working on something, making progress, intermediate milestones (those are usually `#log/unblocked` or no log at all).

### `#log/decision`

Use when a call was made that will affect future work. The test: would a future-you reading this need to know this choice was made and why?

- Paused or killed an initiative
- Picked one vendor over another
- Approved a plan, budget, hiring req
- Settled an internal debate
- Set a policy or process

Not for: deciding to attend a meeting, deciding to reply to an email, micro-choices.

### `#log/meeting`

Use only for substantive meetings where something specific happened. The test: did this meeting produce a decision, an action, a piece of information worth recording, or a relationship change?

- First meeting with a new vendor or partner
- Quarterly review with a team
- Negotiation session
- Difficult conversation
- Meeting where a decision was reached (multi-tag with `#log/decision`)
- Hiring panel debrief

Not for: routine recurring 1:1s with nothing notable, status standups, calendar attendance. If the meeting was a placeholder, skip the log entirely.

### `#log/people`

Use for people-management moments. The test: was a person developed, evaluated, redirected, hired, fired, or onboarded?

- 1:1 where coaching happened
- Performance feedback delivered
- Hiring decision (multi-tag with `#log/decision`)
- Promoted, transferred, restructured
- Difficult feedback given or received
- Team-building or culture moment worth remembering

Not for: routine team check-ins.

### `#log/unblocked`

Use when a problem was solved, a blocker removed, or a fire put out. The test: was something stuck before, and now it isn't?

- Resolved a system outage
- Got a vendor to finally respond
- Cleared a procurement holdup
- Fixed a recurring issue
- Killed a piece of tech debt that was blocking other work

Not for: regular completion of work (that's `#log/shipped`).

### `#log/learned`

Use when something non-obvious was learned. The test: would you tell a peer "I learned X today" and have them find it useful?

- Discovered a vendor's actual capacity is half what they claimed
- Learned that customer churn correlates with X
- Found out about a competitor's move
- Insight from data review
- Lesson from a postmortem

Not for: things that were already known to you. Not for trivia.

### `#log/external`

Use for any interaction with vendors, customers, partners, regulators, advisors, board members. The test: is this someone outside the company whose relationship matters?

- Vendor negotiation
- Customer call
- Partner meeting
- Regulatory interaction
- Board update
- External advisor session

Often multi-tagged with `#log/decision`, `#log/meeting`, or `#log/shipped`.

## Multi-tag guidance

Real life is messy. Multi-tag when warranted; don't force single tags.

Common combinations:
- `#log/meeting #log/decision` — a meeting where a call was made
- `#log/external #log/decision` — agreed terms with a vendor
- `#log/people #log/decision` — made a hiring or org call
- `#log/people #log/meeting` — substantive 1:1
- `#log/shipped #log/unblocked` — finished something that had been stuck

Put the primary tag (the most central category) first. The order matters for skim-reading at year-end.

## When nothing fits

If an entry genuinely doesn't fit any tag, the entry is probably trivia and shouldn't be logged. The cut line for the log is "would future-Andy reviewing this in November care?" If the answer is no, drop it.

If the user insists, ask them which tag is closest. Don't invent a new one.

## When two tags fit equally well

Ask the user once: "Tagging this as `<best guess>` — sound right, or `<alternative>`?" Don't loop on this. One question, accept their answer.
