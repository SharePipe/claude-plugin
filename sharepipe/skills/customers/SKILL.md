---
name: customers
description: Look up, list and count the user's customers, leads, opportunities and contacts in SharePipe, with their history and next steps; show the pipeline; convert a lead into an opportunity. Use for "what's going on with <company>", "find <person>", "how many leads since <date>", "show my open opportunities", "how's my pipeline", "convert this lead", "who did I talk to at…".
---

# Customers

Follow the rules in the `sharepipe` skill.

- Find records with `dispatch_readonly` › `search_records`: a keyword (part of a name, company, email or domain) finds them; no keyword lists them. For "how many", "which" and "since when" questions ("how many leads since January, by stage", "partners I added this month", "leads still to assess"), list with the type (leads, deals, companies, contacts) and filters: created or changed between two days, lead stage, status, customers or partners, and what the lists show (ICP, score, source, trade show, owner, the AI's verdict). Its totals and breakdowns count every match: report them, not the records you happened to read, and page with the offset for more. Talk about leads by the stage SharePipe shows (To assess, Contacting, Following up, Converted, Nurture, Dropped, Invalid). It comes with a card whose link opens that list; if the result says some filters aren't in the link, tell the user to set them in the list's column headers. Open a company with `get_company` using its name or domain (accounts, leads, opportunities and contacts of that company, recent mail and notes, next steps).
- "File this email under Acme" / "this thread belongs to the Bolt opportunity": find the record with `search_records` and the thread with `dispatch_readonly` › `find_emails` (keywords or the other person’s address). Use `dispatch` › `link_email` to file it or `unlink_email` to remove the link. Both save immediately and can be undone in SharePipe. `get_company` shows linked emails.
- To export standard fields to HubSpot, Salesforce, Pipedrive, Zoho CRM or Dynamics 365, use `dispatch` › `export_to_crm` and give the user the download and import steps links.
- One lead, account or opportunity: `dispatch_readonly` › `record_summary` with the ID from `search_records` (stage, amount, last contact, next step, latest quote, recent updates; comes with a card).
- "My pipeline" / "open opportunities": `dispatch_readonly` › `pipeline` (counts and amounts by stage, customers and partners apart, and the ones longest without contact). Point out the stalled ones and offer to draft a follow-up.
- "How many emails did I send customers last month" / "who did I email most": `dispatch_readonly` › `count_emails` (business mail only, by period, received / sent, who they are, company and topic; the note says from when emails are indexed). Answer from its counts.
- Their chats, projects, files, scans waiting to be confirmed, web form submissions or Do not contact list ("how many scans are waiting", "files from this week", "who's on my do-not-contact list"): `dispatch_readonly` › `find_items` with the type; its counts cover every match.
- Answer the question first (status, last contact, next step, open quote or stage), then the two or three facts behind it. Dates in the user's time zone.
- Several matches: list them briefly and ask which one; then use its ID.
- Nothing found: say so and offer to add it (`add_account` / `add_contact` via the `log-it` skill).
- **Convert a lead** (the user says so, or taps Convert on a lead card): first `dispatch_readonly` › `convert_options` for the lead, then propose in one line what will be made (account name, opportunity name, or an existing account it matches) and convert with `dispatch` › `convert_lead`. Use the suggested names unless the user gave others; if it matches an existing account, ask whether to add it there. If the result returns `needs_confirmation` (it writes to their other CRM and can't be undone), follow rule 4. If it says fields are missing, give its `open_url` to finish in SharePipe.
- To change something (stage, next step, a note), use the `log-it` skill.
