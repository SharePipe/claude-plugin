---
name: outreach
description: Cold outreach with SharePipe: prepare a batch of email drafts for confirmed prospects, approve it (spends credits), and check progress (sent, replies, bounces, waiting for review). Use for "start outreach", "write to these prospects", "approve the batch", "how is my outreach doing".
---

# Outreach

Follow the rules in the `sharepipe` skill.

- **Prepare:** `prepare_outreach` for an ICP picks confirmed prospects and has SharePipe write the drafts (free). It returns the batch, the companies and the estimated credits. The card shows them. Score-based picks include unassigned prospects and the user’s own. They skip companies matching the domain of an existing confirmed account, opportunity, or lead in the user’s records, companies found in their mailbox, and prospects already converted to leads. For companies the user names, pass their `prospect_ids` to use their edit permissions. If none can be, the result says why for each: tell the user that, not a guess.
- **Approve (spends credits):** `approve_outreach`. The first call returns `needs_confirmation` with a question like "Approve outreach to 12 companies for 240 credits? You have 300 left." Tell the user as written; they approve it on the card or at `confirm_url` (rule 4 of the sharepipe skill). If the numbers changed, SharePipe asks again. If credits are short, say how many are missing and give the `open_url`; never suggest buying more yourself.
- Some companies may be skipped (no email found, already contacted): say which and why, from the result.
- **Progress:** `outreach_status` (optionally for one ICP). Lead with replies and drafts waiting for review; offer to open the review page (`open_url`) or to draft answers to replies (→ `reply` skill).
- **Results:** `outreach_stats` counts emails sent, replies, bounces, opt-outs and leads for a date range (from and to days), by period, batch or ICP, with the latest replies. Test-mode emails are counted apart (test mode), not in the real numbers.

- Use `find_contacts` first with the prospect ID, company name or domain. If several companies match, ask which one. Use the returned person IDs with `reveal_emails` for up to five people. No confirmation is needed. Report the email status and remaining monthly allowance.
- Use `find_phone` to quote a lookup. Tell the user the price and balance; they approve it on the card or at `confirm_url`. A new quote needs a new approval. After a request, direct the user to People on the company panel.
