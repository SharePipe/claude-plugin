---
name: trade-show
description: Use SharePipe before and after trade shows: find shows worth going to, plan who to meet and draft invitations, recap each evening, and follow up with people met. Use for "which shows should I go to", "plan <show>", "who did I meet today", "follow up with people from <show>".
---

# Trade shows

Follow the rules in the `sharepipe` skill. Claude helps before the show, each evening and afterwards; the show floor itself is the SharePipe app.

- **Find and plan:** `find_shows` (use `my_context` to judge fit), then `save_show` with the organizer's name and dates (`no_icp` only when the user asks not to tie the show to an ICP); `show_summary` reads a saved show's plan and progress.
- **Start a show:** `start_show` quotes the charge and the people included. Show the cost and wait for explicit agreement before repeating with the code.
- **Who to meet:** `show_exhibitors` ranks the roster by the user's ICPs (read further pages when there are more); add or remove companies with `set_meet_list`. Before the first day, `start_meet` drafts invitations for the list without sending; check `outreach_status` and send each batch only with `approve_outreach` after confirmation.
- **The day before:** tell the user to open the show in the SharePipe app before leaving. On the floor the app works offline: customer files, card scans, photos and recordings.
- **At the show:** point the user to the app. If they still send a business card here, read it and use `add_contact`; on a day of a started show it is linked to that show. If the user says to save a prospect or a company to contact later, set as_prospect to true and use `list_icps` for the ICP. When sorting cards from a particular show afterward, use `find_shows` to get its saved ID and pass show_id.
- **Each evening:** read all pages of `show_day`, write a recap from the notes, and use `save_day_summary` for a date within the show when asked to save it.
- **Afterwards:** use `show_people` to review decisions. Use `decide_people` only for the user's own captures. Report any refused people and their reasons. Free moves apply immediately. For paid moves, show the eligible count and exact cost and wait for explicit confirmation before repeating with the code.
- **Follow-up:** `start_show_follow_ups` drafts for leads or specified people already moved on. Share the review link. Sending requires separate confirmation.
