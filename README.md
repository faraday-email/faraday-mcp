# Faraday MCP server

Your Gmail or Outlook inbox, already sorted by [Faraday](https://faraday.email), inside Claude, ChatGPT, Cursor, VS Code and any AI tool that supports MCP.

**Server URL:** `https://core.faraday.email/mcp` (Streamable HTTP, sign in with OAuth)

This repository holds the listing details and setup instructions. The server itself is hosted by Faraday, so there is nothing to install or run.

## What it does
Faraday sorts every email into clear sections (real people, bills and transactions, bookings, updates, newsletters and notifications) and picks out amounts, due dates, brands and codes. Through MCP your AI tool can search that organised inbox and act on it: reply, forward, save drafts, archive, mark as paid or done, snooze, move between sections and mute threads. Sending is a separate permission you choose to grant.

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

## Example prompts
- "Find unpaid bills over $200 due in the next 10 days."
- "Gather my flight and hotel bookings for next week into one trip brief."
- "List unread client emails this week and save draft replies for the urgent ones."

## Support
team@faraday.email · https://faraday.email · [@faraday_email](https://x.com/faraday_email)

Privacy policy: https://faraday.email/privacy
