# SharePipe for Claude

Work your sales pipeline from Claude: today's to-dos, replies to customers, follow-ups, leads and opportunities, quotes, prospecting and outreach, saved to your SharePipe records.

## Install

In Claude Code:

```
/plugin marketplace add SharePipe/claude-plugin
/plugin install sharepipe@sharepipe
```

Then type `/sharepipe`. Claude asks you to sign in to SharePipe and allow access the first time.

SharePipe is in invite-only beta: you need a SharePipe account to connect.

## What's inside

- `sharepipe/.mcp.json`: the SharePipe connector.
- `sharepipe/skills/`: how Claude uses it for each kind of task (today, customers, quote, log-it, reply, meeting prep, prospecting, outreach, trade shows).

This repo is published from SharePipe's app repository; changes made here are overwritten.
