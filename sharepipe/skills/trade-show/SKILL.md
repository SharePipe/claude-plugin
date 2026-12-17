---
name: trade-show
description: Use SharePipe around trade shows: save the people and cards met at the booth, log conversations, and follow up afterwards. Use for "I'm at <show>", "add this card from the show", "follow up with people from <show>".
---

# Trade shows

Follow the rules in the `sharepipe` skill.

- **At the show:** each business card or person → `add_contact` (read the card yourself). On a day the user attends a show in SharePipe, the contact is linked to that show automatically. A quick note on what they wanted → `log_follow_up` on that contact's company, with a next step.
- **Afterwards:** find the people met there with `search_records` (by name or company) and help draft follow-ups (→ `reply` for replies; for new emails, draft them and give the `open_url` to send from SharePipe).
- Planning a show, exhibitor research and booth schedules live in SharePipe: tell the user to open Trade shows in SharePipe. The SharePipe app works offline on the show floor: customer files, card scans and recordings.
