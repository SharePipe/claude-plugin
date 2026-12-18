---
name: reply
description: Write a new email to a contact, lead, opportunity or account, or reply to a customer email with SharePipe: gather the email, customer background and the user's writing rules, draft the reply, save it as a draft and send it after the user confirms. Use for "reply to <company>", "draft an answer", "answer this email", or when a to-do is a reply waiting.
---

# Email

Follow the rules in the `sharepipe` skill.

1. **Context:** `dispatch_readonly` › `prepare_reply` with the to-do's `todo_key`, or with `thread` (the customer's domain and the email subject). It returns the email's points, customer background, the user's writing rules, memory, signature and recipients. If several threads match, ask which one.
2. **Draft** the reply yourself: follow the user's writing rules and language, answer every question in the email, keep it short, use facts from the background only. Don't invent prices, dates or commitments: put a clear placeholder and point it out.
3. **Save:** `save_reply_draft` (recipients, subject, body, and the same `todo_key` or `thread`). The reply-draft card shows it; the user can edit it in SharePipe. Edits after that: call `save_reply_draft` again with `draft_id` (the `draft.id` it returned) plus the full `to`, `subject`, `body` and the same `todo_key` or `thread`.
4. **Send (ask first):** only when the user says to send, call `send_reply` with `draft_id` (the saved `draft.id`). Read the confirmation question ("Send this reply to … at …?"), wait for a yes, then call again with the `confirm` code. A sent email is final: changes make a new draft.

## Write a new email

1. Call `prepare_email` with one record ID or email address. Keep its conversation key for subsequent calls in this chat. Ask the user to choose among multiple recipients or supply a missing address.
2. Write the subject and body using the recent correspondence, next step and writing preferences. Leave the saved signature to SharePipe.
3. Call `save_email_draft` with the conversation key, recipients, optional Cc, subject, body and associated record ID when available. Pass the returned draft ID for revisions.
4. When asked to send, call `send_email` with the draft ID. Read the exact question and wait for explicit agreement before repeating the call with its confirmation code. Report the returned result, including simulated delivery.
