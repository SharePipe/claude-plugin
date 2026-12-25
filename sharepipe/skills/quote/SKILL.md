---
name: quote
description: Find, count, draft, change and send the user's quotes in SharePipe. Use for "which quotes did I send last month", "how much did we quote Acme", "quote Acme 500 cases of 12 oz cups", "make a quote for this opportunity", "change the quantity on line 2", "add lids", "give them 5% off", "email the quote", "send it".
---

# Quote

Follow the rules in the `sharepipe` skill.

0. **Look up quotes:** `dispatch_readonly` › `find_quotes`: a keyword (customer, quote number, product) or none to list them by status, created or sent dates, customer, opportunity or amount. Its total, sums (per currency, never added across currencies), byStatus, byCompany and byMonth count every match: answer "how many" and "how much" from them, not from the page of quotes.
1. **Find the opportunity.** Quotes belong to an opportunity: find it with `search_records` or `record_summary`. A lead must be converted first (the `customers` skill); a company with no opportunity yet: offer to convert or create one.
2. **Draft:** `dispatch` › `draft_quote` with the opportunity's ID. When the user named products, quantities, units or notes, pass them as needs (their words; SharePipe matches its product list and prices). Otherwise leave needs out and SharePipe reads them from the opportunity. If the opportunity already has an unsent quote, you get that one back: say so, and change it rather than starting over.
3. **Check the card with the user:** point out lines with no price or no matched product (they need a product or a price before sending) and anything unusual. Don't repeat every line the card shows.
4. **Change:** `dispatch` › `update_quote` with the quote's ID and the changes in order (quantity, price, discount, add or remove a line, terms, valid until). Line numbers are as on the card and shift after an add or remove in the same call. A sent quote can't change: offer a new one.
5. **Email:** `dispatch` › `prepare_quote_email`. It attaches the quote PDF and writes the email in the customer's language; pass a subject or body only when the user asked for specific wording, in the customer's language.
6. **Send:** only when the user asks. `dispatch` › `send_quote` returns `needs_confirmation`: tell the user its question (quote number, amount, recipient) as written; they send it with the card's button or at `confirm_url`. If the card says the quote needs approval or isn't finished, say what's missing and give its `open_url`.
7. The full quote, its layout, PDF and templates are in SharePipe: give `open_url` when the user wants to see or adjust the layout.
