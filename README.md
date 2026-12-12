# Faraday MCP server

Your Faraday inbox, with every email sorted and enriched, now inside every AI tool you use. It works inside Claude, ChatGPT, Cursor, VS Code and any AI tool that supports MCP, and [Faraday](https://faraday.email) is the email client behind it.

**Server URL:** `https://core.faraday.email/mcp` (Streamable HTTP, sign in with OAuth)

This repository holds the listing details and setup instructions. The server itself is hosted by Faraday, so there is nothing to install or run.

## What it does
Faraday is an AI email client for Gmail and Outlook accounts. It does the sorting work as each email arrives: it places the message in a category, and it pulls out the details that matter, such as bill amounts, due dates, payment status, booking times, order status and the brand behind the message. This server connects that enriched inbox to Claude, ChatGPT, Cursor and any other AI tool that supports MCP, a standard way for AI tools to use outside services. Your AI tool is no longer guessing from a plain list of messages. It can ask Faraday for exactly the emails you mean, and it can use actions that only Faraday offers, such as marking a bill as paid.

## Connect
1. Open your AI tool's MCP or connectors settings.
2. Add `https://core.faraday.email/mcp`.
3. Sign in with the Faraday account that holds your Gmail or Outlook mail.
4. Approve the permissions you want: search, inbox actions and sending are separate.

You need a Faraday account; it is free for seven days. Full guide: https://faraday.email/blog/faraday-mcp-server-launch-2026

### Cursor
```json
{ "mcpServers": { "faraday": { "url": "https://core.faraday.email/mcp" } } }
```
### VS Code
```json
{ "servers": { "faraday": { "type": "http", "url": "https://core.faraday.email/mcp" } } }
```
### Claude Code
```
claude mcp add --transport http faraday https://core.faraday.email/mcp
```
### Grok Build
```
grok mcp add --transport http faraday https://core.faraday.email/mcp
```

## Tools
| Tool | What it does |
| --- | --- |
| `whoami` | Return the connected mailbox profile for this token: identity, subscription summary, app usage, preferences, and whether write/send tools are available for the granted scopes. |
| `search_emails` | Search the connected mailbox and return matching email cards. |
| `get_message` | Load one chosen email card with its body, plus the other email cards from the same thread. |
| `get_attachment` | Return one attachment from a chosen message as attachment metadata plus an embedded MCP binary resource. |
| `send_email` | Send a new email from the currently connected Faraday account. |
| `reply_to_message` | Reply to an existing message when Faraday marks the message as replyable. |
| `forward_message` | Forward the chosen message to someone else, preserving the original message content and optionally including its attachments. |
| `save_draft` | Save or update a draft instead of sending now. |
| `update_marker` | Change one or more message markers. |
| `snooze_message` | Snooze one or more messages until a future ISO 8601 datetime. |
| `move_to` | Move a chosen message into a Faraday mail category when the message is movable. |
| `unsubscribe` | Unsubscribe from the chosen message when unsubscribe data is available. |
| `mute_thread` | Toggle mute on an existing mailbox thread. |

## Things you can ask
Once Faraday is connected, try asking your AI tool things like these.

- "Collect all the paid invoices of $200 and above from last month and make an expense sheet from them."
- "Schedule a daily digest of all Technology newsletters from The Ken at 8 am every day."
- "Every Monday at 9 am, find my bills that are overdue or due in the next 7 days, add up what I owe in each currency, and list the payment links."
- "Find the unpaid bills from my phone company and, once I confirm I've paid them, mark them as paid."
- "Add up everything I spent last month on receipts and card transactions, grouped by food, shopping, travel and utilities."
- "For each of my bank accounts, find the most recent transaction and tell me the balance it shows."
- "Find my latest credit card statements and tell me, for each card, the amount due, the due date and the period it covers."
- "Find orders over $100 that are still shipped or delayed, show the item, shop and amount for each, and tell me which one has waited the longest."
- "Find the automatic out of office replies I got this week and list who is away, when they are back and who they say to contact instead."
- "Show every sign in alert from the past week with the device and location, and point out any that look unusual."

A note on schedules: Faraday does not run schedules itself. For the requests that say "every day" or "every Monday", your AI tool needs its own scheduled tasks feature. It runs the request at the time you choose, and Faraday answers the email questions and carries out the actions you have allowed each time.

## Support
team@faraday.email · https://faraday.email · [@faraday_email](https://x.com/faraday_email)

Privacy policy: https://faraday.email/privacy
