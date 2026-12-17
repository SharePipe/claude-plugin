---
name: customers
description: Look up the user's customers, leads, opportunities and contacts in SharePipe, with their history and next steps; show the pipeline; convert a lead into an opportunity. Use for "what's going on with <company>", "find <person>", "show my open opportunities", "how's my pipeline", "convert this lead", "who did I talk to at…".
---

# Customers

Follow the rules in the `sharepipe` skill.

- Find records with `dispatch_readonly` › `search_records` (it matches record names; for a person, search their name or company). Open a company with `get_company` using its name or domain (accounts, leads, opportunities and contacts of that company, recent mail and notes, next steps).
- One lead, account or opportunity: `dispatch_readonly` › `record_summary` with the ID from `search_records` (stage, amount, last contact, next step, latest quote, recent updates; comes with a card).
- "My pipeline" / "open opportunities": `dispatch_readonly` › `pipeline` (counts and amounts by stage, customers and partners apart, and the ones longest without contact). Point out the stalled ones and offer to draft a follow-up.
- Answer the question first (status, last contact, next step, open quote or stage), then the two or three facts behind it. Dates in the user's time zone.
- Several matches: list them briefly and ask which one; then use its ID.
- Nothing found: say so and offer to add it (`add_account` / `add_contact` via the `log-it` skill).
- **Convert a lead** (the user says so, or taps Convert on a lead card): first `dispatch_readonly` › `convert_options` for the lead, then propose in one line what will be made (account name, opportunity name, or an existing account it matches) and convert with `dispatch` › `convert_lead`. Use the suggested names unless the user gave others; if it matches an existing account, ask whether to add it there. If the result returns `needs_confirmation` (it writes to their other CRM and can't be undone), follow rule 4. If it says fields are missing, give its `open_url` to finish in SharePipe.
- To change something (stage, next step, a note), use the `log-it` skill.
