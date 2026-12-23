---
name: log-it
description: Save sales activity to SharePipe: a call, visit or email summary as a follow-up, meeting notes, a business card or new contact, a new company, or moving a lead or opportunity to another stage. Use for "log this call", "save these notes", "add this card", "move Acme to quote", "remember that…".
---

# Log it

Follow the rules in the `sharepipe` skill. Everything here is saved directly (marked "via Claude", undoable in SharePipe); don't ask before saving, say what you saved in one line.

- **A call, visit, email or chat with a customer** → `log_follow_up` (`record`: the record ID, domain or name; `text`: what happened, in the user's words, tidied; `channel`; `next_step` and `next_date` when there is one — ask for the date only if a next step was mentioned without one).
- **Meeting notes or a transcript** → `save_meeting_notes`. You write the summary, decisions and action items; SharePipe stores them on the record.
- **A business card or a new person** → read the card yourself and call `add_contact` with the fields you can see (name, email, phone, title, company, website). At a trade show, SharePipe links today's show. If the user says to save a prospect or a company to contact later, set as_prospect to true and use `list_icps` for the ICP. When sorting cards from a particular show afterward, use `find_shows` to get its saved ID and pass show_id.
- **A new company** → `add_account`.
- **Move a lead or opportunity** → `update_stage`. If the user's words don't map clearly to a stage, `describe update_stage` lists them; ask.
- **Something to reuse later** (a product fact, an objection and the answer that worked, a competitor note) → `save_knowledge`. A personal preference or standing instruction ("always copy my manager on quotes over $10k") → `remember`.
- When `log_follow_up`, `update_stage` or `save_meeting_notes` finds several matching records, ask which one and retry with its ID. When `add_contact` reports possible duplicates, tell the user which existing contacts look the same and ask whether to add a new one anyway or log on the existing one instead.
