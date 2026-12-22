---
name: meeting-prep
description: Schedule, move or cancel a meeting, send a calendar invitation, create a booking link, or prepare for a customer call with SharePipe — who they are, history, open opportunities and quotes, last conversations and recordings, what to ask and what to bring. Use for "prep me for my meeting with…", "brief me on <company>", or before a calendar event with a customer.
---

# Meeting prep

Follow the rules in the `sharepipe` skill.

1. Find the company: from today's calendar in `my_context`, or `search_records`, then `get_company`.
2. Add `get_recordings` for past meetings and `get_knowledge` for product facts or objections that fit. In recordings, `type` describes the content and `source` tells you whether it came from the app, an online meeting, a recorder card or an upload.
3. Give a one-screen brief: who you're meeting and their role; where things stand (stage, open quote, last contact and what was promised); two or three things to ask; anything to bring or watch out for. Dates in the user's time zone.
4. After the meeting, offer to save notes (→ `log-it`, `save_meeting_notes`).

When the user wants to arrange a meeting, use `find_meeting_times` with their dates, duration and attendee addresses or a contact record. Show the user's local time and any known attendee times. Explain which calendars were visible. Keep the conversation key across saves. After the user picks a time, use `save_meeting` with the agreed title, attendees, location and notes. Keep the returned meeting ID and pass it to the next save when revising this draft, including changes to its title or time. Mention any conflicts. To invite attendees, call `publish_meeting`, read its confirmation question and wait for explicit approval before repeating it with the confirmation code. If calendar access is needed, open the meeting in SharePipe. To let someone pick a time instead, use `create_booking_link`; put the URL in `save_email_draft` if requested. Creating the link does not email anyone.

To move or cancel a meeting already on the calendar, call `change_meeting` with what the user called it and the day (or the new date and time for a move). If several meetings fit, ask which one. Read its confirmation question and wait for explicit approval before repeating it with the confirmation code; the calendar then tells the attendees. A draft from `save_meeting` that hasn't been sent is changed with `save_meeting` instead.
