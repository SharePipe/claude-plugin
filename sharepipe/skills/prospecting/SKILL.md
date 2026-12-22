---
name: prospecting
description: Find new customers with SharePipe: ideal customer profiles (ICPs), a free sample of scored companies, and confirming or dropping new prospects. Use for "find more customers like…", "who should I sell to", "set up / change my ICP", "score a sample", "review new prospects".
---

# Prospecting

Follow the rules in the `sharepipe` skill.

1. **ICP:** `list_icps` shows what exists. To create or change one, talk it through (industry, size, region, buyer roles, why they buy), then write it yourself and call `save_icp` (same name and track updates it; `describe save_icp` has the fields). It's saved and confirmed at once.
2. **Sample:** `run_sample` scores a free sample of about ten companies for an ICP. It may answer `pending` with a `run_id`: tell the user it usually takes under a minute, then call `sample_result` with that `run_id`. The sample card lets the user mark each score right, too high or too low, or flag a wrong website. After feedback the reporter stops using that site. Other workspaces keep it until independent agreement, a failed site verification, or an admin decision.
3. **Feedback:** feedback sent from the sample card is already saved: don't call `sample_feedback` again for it. Feedback the user types in chat → `sample_feedback`. Either way, adjust the ICP's criteria from what they said and `save_icp` again. Offer another sample if the change was large.
4. **New prospects:** `pending_prospects` lists companies waiting for the user's decision; the card has Keep / Drop with an optional reason. Decisions the user gives in chat go to `confirm_prospects` (one call for the whole set).
5. **The prospect list:** `find_prospects` lists and counts it (by ICP, stage, score, source, owner, the day added; its total and breakdowns cover every match). Use it for "how many prospects did we add this month", "which ones replied", "show my 5-score companies".
6. Next: kept prospects can go into outreach (→ `outreach` skill).
