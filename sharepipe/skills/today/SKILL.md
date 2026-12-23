---
name: today
description: >-
  The user's SharePipe to-dos and day: replies waiting, follow-ups due, opportunities to move, today's meetings. Use for "what's on today", "morning brief", "what needs me", "anything urgent", "what needs my confirmation", "add my tasks from meetings", or at the start of a workday.
---

# Today

Follow the rules in the `sharepipe` skill (start with `my_context`).

1. Call `needs_attention`. It returns the to-do card; `my_context.today.calendar` has today's meetings.
2. Lead with what matters most, in at most five lines: replies customers are waiting for, follow-ups due today or overdue, meetings today (time in the user's zone, with the company). Don't re-list every card row.
3. Offer the next move for the top item: "Draft the reply" (→ `reply` skill), "Prep for the 2 PM with Acme" (→ `meeting-prep`), "Log it" (→ `log-it`).
4. When the user says something is done or not needed, call `dispatch` › `mark_handled` with that item's `key` (only items whose `actions` include `mark_handled`; for the others give the item's `open_url`). It saves directly; say so in one line.
5. If the list is empty, say they're caught up and offer prospecting or outreach progress.

When suggestions await review, call `dispatch_readonly` › `list_review_items` (optionally by group). Ask about each item unless the user already chose a set, such as all their meeting tasks. Send those choices via `dispatch` › `decide_review_items` with the exact group and id, up to 20 at once. Re-list after each page of 10 when the user asked for all. Stop on failures or when the page stops changing. Report what changed, what was already handled, and which changes can be undone in Settings. Use the supplied App links for meetings, drafts and items needing another choice. Older suggestions (no news lately, already in the records, not a sale, or past due) aren't counted or listed; mention `older.count` only if the user asks about them, with its App link.
