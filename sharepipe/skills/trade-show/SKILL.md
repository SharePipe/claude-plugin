---
name: trade-show
description: Use SharePipe around trade shows: save the people and cards met at the booth, log conversations, and follow up afterwards. Use for "I'm at <show>", "add this card from the show", "follow up with people from <show>".
---

# Trade shows

Follow the rules in the `sharepipe` skill.

- **At the show:** each business card or person → `add_contact` (read the card yourself). On a day the user attends a show in SharePipe, the contact is linked to that show automatically. A quick note on what they wanted → `log_follow_up` on that contact's company, with a next step.
- **Each evening:** read all pages of `show_day`, write a recap from the notes, and use `save_day_summary` for a date within the show when asked to save it.
- **Afterwards:** use `show_people` to review decisions. Use `decide_people` only for the user's own captures. Report any refused people and their reasons. Free moves apply immediately. For paid moves, show the eligible count and exact cost and wait for explicit confirmation before repeating with the code.
- **Follow-up:** `start_show_follow_ups` drafts for leads or specified people already moved on. Share the review link. Sending requires separate confirmation.
- Planning a show, exhibitor research and booth schedules live in SharePipe: tell the user to open Trade shows in SharePipe. The SharePipe app works offline on the show floor: customer files, card scans and recordings.
