---
name: today
description: The user's SharePipe to-dos and day: replies waiting, follow-ups due, opportunities to move, today's meetings. Use for "what's on today", "morning brief", "what needs me", "anything urgent", or at the start of a workday.
---

# Today

Follow the rules in the `sharepipe` skill (start with `my_context`).

1. Call `needs_attention`. It returns the to-do card; `my_context.today.calendar` has today's meetings.
2. Lead with what matters most, in at most five lines: replies customers are waiting for, follow-ups due today or overdue, meetings today (time in the user's zone, with the company). Don't re-list every card row.
3. Offer the next move for the top item: "Draft the reply" (→ `reply` skill), "Prep for the 2 PM with Acme" (→ `meeting-prep`), "Log it" (→ `log-it`).
4. When the user says something is done or not needed, call `dispatch` › `mark_handled` with that item's `key` (only items whose `actions` include `mark_handled`; for the others give the item's `open_url`). It saves directly; say so in one line.
5. If the list is empty, say they're caught up and offer prospecting or outreach progress.
