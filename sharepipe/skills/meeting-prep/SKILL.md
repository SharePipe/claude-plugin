---
name: meeting-prep
description: Prepare for a customer meeting or call with SharePipe: who they are, history, open opportunities and quotes, last conversations and recordings, what to ask and what to bring. Use for "prep me for my meeting with…", "brief me on <company>", or before a calendar event with a customer.
---

# Meeting prep

Follow the rules in the `sharepipe` skill.

1. Find the company: from today's calendar in `my_context`, or `search_records`, then `get_company`.
2. Add `get_recordings` for past meetings and `get_knowledge` for product facts or objections that fit.
3. Give a one-screen brief: who you're meeting and their role; where things stand (stage, open quote, last contact and what was promised); two or three things to ask; anything to bring or watch out for. Dates in the user's time zone.
4. After the meeting, offer to save notes (→ `log-it`, `save_meeting_notes`).
