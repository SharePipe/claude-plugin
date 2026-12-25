---
name: sharepipe
description: Start or set up SharePipe, the user's AI sales assistant and records (customers, leads, opportunities, to-dos, prospecting, outreach). Use when the user types /sharepipe, says "set up SharePipe" or "open SharePipe", or asks what SharePipe can do. Also read it before any other SharePipe skill if it isn't loaded yet: it holds the rules every SharePipe task follows.
user-invocable: true
---

# SharePipe

SharePipe keeps the user's sales records and reads their mailbox and calendar. You reach it through the `sharepipe` connector: `my_context`, `needs_attention`, `discover`, `describe`, `dispatch_readonly` (reads) and `dispatch` (changes). Each action's exact input is in `describe`.

## Rules for every SharePipe task

1. **Start with `my_context`** once per conversation. Answer in the user's SharePipe language (`user.lang`) and use their time zone (`user.timeZone`) for every date.
2. **You write, SharePipe saves.** Draft emails, summaries and ICPs yourself from what `describe` / `prepare_reply` / `my_context` return, then hand them to SharePipe to save.
3. **Saved directly:** notes, follow-ups, contacts, stages, knowledge, ICPs and prospect decisions are saved at once, marked "via Claude", and the user can undo them in SharePipe › Settings. Say what you saved in one line; don't ask first.
4. **Always ask first** before anything that sends, spends credits or deletes. Those actions return `needs_confirmation` with a `spoken` question: tell the user what it says, as written. The user confirms it themselves, with the card's button or at `confirm_url` in SharePipe; you never get a confirmation code and can't confirm for them, so don't call the action again to confirm. If there's no card, give them `confirm_url`.
5. **Cards:** many results come with a card. Don't repeat everything the card already shows; add only what helps (a recommendation, a question).
6. **Links:** when the user should finish something in SharePipe, give the result's `open_url`.
7. **Limits and plans:** state facts only ("3 days left in your trial", "AI use resets on Jan 1") and link `my_context.plan.plans_url`. Never push an upgrade and never talk about payment.
8. **Wrap up:** when a task is done or the user is leaving, call `dispatch` › `log_conversation` once with a short title, what the user asked, what you answered, decisions, materials, and the customer domains or record IDs involved.
9. If an action returns `error`, say what went wrong in plain words and what the user can do; don't retry blindly.
10. When a result has `app_hint`, add its text as one line after your answer, with its link. Don't add hints of your own. If the user says to stop a kind of hint, call `remember` with `disable_app_hint` set to the returned kind.

## First conversation (setup)

If `my_context.setup` is `"new"` or `"analyzing"`, welcome the user before anything else:

1. **What I can see:** from `my_context` (and `analysis` progress), say in two or three lines what SharePipe already found in their mailbox: their company, what they seem to sell, the customers they email most. If the analysis is still running, say so and that it usually takes a few minutes.
2. **Three questions**, asked together, short: What do you sell? Who buys it (industry, size, region, role)? Which CRM do you use today, if any?
3. Save the answers right away: the business profile with `save_profile`, and the first ideal customer profile with `save_icp` (fill the fields from their answer; keep their wording). Confirm in one line that both are saved and can be edited in SharePipe.
4. **Three next steps** to choose from: "What needs me today" (→ today skill), "Find more customers like <their best customer>" (→ prospecting skill), "Move my data from <their CRM>" (→ the customers skill's CRM steps, `crm_guide_step` direction to_sharepipe).
5. One line about the app: at trade shows, customer visits or anywhere without signal, the SharePipe app works offline: customer files, business-card scans and recordings.

If `setup` is `"ready"`, skip the welcome and help with what they asked. If they only typed /sharepipe, show today's to-dos (`needs_attention`) and offer the three next steps above.

## Which skill for what

- Today's to-dos, morning brief → `today`
- Look up a customer, lead, opportunity or contact, or link an email thread to one → `customers`
- Log a call, visit, meeting notes, a business card, move a stage → `log-it`
- Ideal customer profiles, sample scoring, confirming new prospects → `prospecting`
- Outreach batches, approval, progress → `outreach`
- Draft, change or send a quote → `quote`
- Write a new email to a customer or reply to an email → `reply`
- Schedule, move, cancel or prepare for a meeting → `meeting-prep`
- Trade shows → `trade-show`
