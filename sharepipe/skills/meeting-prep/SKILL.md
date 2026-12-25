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

When the user wants to arrange a meeting, use `find_meeting_times` with their dates, duration and attendee addresses or a contact record. Show the user's local time and any known attendee times. Explain which calendars were visible. Keep the conversation key across saves. After the user picks a time, use `save_meeting` with the agreed title, attendees, location and notes. Keep the returned meeting ID and pass it to the next save when revising this draft, including changes to its title or time. For online meetings, leave the platform empty to use the organizer’s default. If the user names Google Meet or Microsoft Teams, pass that name in `platform`. If the account needs to be connected again, show the returned Settings link and let the user complete setup. For an existing meeting link, pass its URL or the full invitation in `joinUrl`. SharePipe reads the tool, link, ID and passcode. Pass `meetingCode` if the user supplied it separately. For a meeting already published by SharePipe, reuse its meeting ID to stage a tool change. To switch back, name the mailbox's Google Meet or Microsoft Teams in `platform` and omit the pasted details. Mention any conflicts. To invite attendees, call `publish_meeting` and tell the user its confirmation question; they confirm on the card or at `confirm_url`. When replacing a sent Outlook Teams invitation, explain that confirmation sends a new invitation and then cancels the original. If the old invitation remains, offer Cancel old. A Teams series that has started must be changed in Outlook. Keep the title, time, duration and guests when changing tools. If calendar access is needed, open the meeting in SharePipe. To let someone pick a time instead, use `create_booking_link`; put the URL in `save_email_draft` if requested. Creating the link does not email anyone.

To move or cancel a meeting already on the calendar, call `change_meeting` with what the user called it and the day (or the new date and time for a move). If several meetings fit, ask which one. Tell the user its confirmation question; they confirm on the card or at `confirm_url`, and the calendar then tells the attendees. A draft from `save_meeting` that hasn't been sent is changed with `save_meeting` instead.
