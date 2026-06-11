# plg-meetings

Meeting agenda management for Andy's workflow. Backed by Google Drive and Google Calendar.

## What it does

Lets you add agenda items to meeting-specific Google Docs from any chat context. Resolves the meeting against your calendar, finds or creates the agenda doc in `/Meeting Agendas/`, groups items by theme, and handles meetings you don't own via a sidecar index file.

## Skills

- **agenda-add**: append items to a meeting's agenda doc. Triggers on phrases like "add X to the agenda for Y".

## Prerequisites

- Google Calendar MCP connected
- Google Drive MCP connected
