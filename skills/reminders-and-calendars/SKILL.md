---
name: reminders-and-calendars
description: Use this guide when the customer asks about iCloud reminders, a shopping list, what is due or overdue, calendar events, or iCloud Notes.
metadata:
  title: Read and change reminders and calendars
  page-description: "Read and change iCloud reminders, calendar events and notes through Port OS, including shopping lists and what is due or overdue."
  guide-id: reminders-and-calendars
  capabilities: reminders-provider calendar-provider notes-provider
  content-authorship: HUMAN_MIXED_WITH_AI
  author: Port OS Team
  last-modified: 2026, october, 22
---

# Read and change reminders and calendars

Find reminders with a query for a reminders provider, such as iCloud, across every authorized account. Ignore generic plugin catalogs and old unrouted records. Fetch the exact schema from [the directory](https://portoperatingsystem.com/docs/for-ai/capability-interfaces.md) before you send, and use only the commands the route declares. Do not substitute your own task for a named service.

## Reminders

The `reminders-provider` interface declares `list-reminders`, `create-reminder`, `update-reminder` and `delete-reminder`. Older iCloud routes may declare listing only. The Port OS task guide `portos://guides/reminders`, bundled with the connected-home skill, covers lists, due dates, time zones, pagination and read-back.

- Reading needs no confirmation. An empty result proves only that the queried selection is empty.
- Ask first before you delete, and before a bulk change. Creating or completing a single reminder the customer asked for needs no extra confirmation.
- Send each change once and re-list to verify. Accepted control proves dispatch only. A timeout leaves the outcome unknown, so inspect before you retry.

## Calendars

Discover an authorized `calendar-provider` route. Use `list-calendars` to find a calendar ID and `list-events` to read events. Supply `startDate` and `endDate` together as inclusive local dates and use an IANA `timeZone` when the customer has a known time zone. The iCloud Calendar route defaults to seven days starting today and accepts ranges up to 31 days. Use the returned date-only fields for all-day events. An all-day end date is exclusive.

## Notes

Discover an authorized `notes-provider` route. Use `list-note-folders` to find a folder ID, `list-notes` to find a note, and `get-note` with its ID to read the plain-text body. Follow `nextCursor` with the same selection, including when a page contains no matches. Report any access error returned for a protected note.

Read [authorization rules](https://portoperatingsystem.com/docs/for-ai/guides/authorization-rules.md) and [async outcomes](https://portoperatingsystem.com/docs/for-ai/guides/using-the-api.md).
