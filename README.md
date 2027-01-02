# Juncts: MCP server for LinkedIn, WhatsApp, Telegram, Instagram and X messages

![Juncts](./plugin/assets/icon.png)

**Is there an MCP server for Instagram DMs, WhatsApp, Telegram or LinkedIn that works with Claude or ChatGPT?** Yes. [Juncts](https://juncts.com/?utm_source=github&utm_medium=readme&utm_campaign=s9) is an inbox for LinkedIn, WhatsApp, Telegram, Instagram and X with an MCP server, so Claude (Desktop, claude.ai, Claude Code) can catch you up, find a conversation, save reply drafts for you to review and, if you allow it, send. ChatGPT connects to the hosted server as a custom connector (steps [below](#chatgpt-not-yet-verified), not yet verified).

**Instagram DMs:** Juncts reads your conversations and message requests and saves reply drafts. It works through your signed-in browser, so you do not put your Instagram password in a settings file. Instagram sending is built but not yet live-verified, and it is the least verified of the five services.

## Price and trial

- **Starter:** $7.99 a month. One connected inbox, 100 AI agent actions a week (reading is free). 14-day free trial, no card needed.
- **Pro:** $19.99 a month. All five services and unlimited AI agent actions. No trial.

## What you need

- A Juncts account with an active trial or subscription.
- A desktop Chromium browser (Chrome, Brave, Edge or Arc, version 116 or newer) with the Juncts extension and at least one connected inbox.
- A signed-in Juncts tab, kept open while your assistant works. Juncts reaches your messages through that tab.

## What it can't do

- No email. Only the five services above.
- It is not an official API. Juncts is not approved by, endorsed by or affiliated with LinkedIn, X, Meta, WhatsApp, Telegram, Anthropic or OpenAI.
- It runs through your own signed-in session or linked device. A service can change and break a feature, and some services' terms restrict unofficial clients (WhatsApp can ban a number). See [what each service supports](https://juncts.com/docs/supported-services).

## Set up in Claude Desktop

1. Sign up, add the extension and connect an inbox.
2. Download [juncts.mcpb](https://juncts.com/downloads/juncts.mcpb) (also in Juncts, Settings, Agents) and open it. Claude Desktop installs it; Node.js is not needed.
3. In Juncts, Settings, Agents, choose what the assistant may do. **This local connection starts at Full, which includes sending.** Choose *Drafts* if you want to send everything yourself.
4. Restart Claude Desktop, keep the Juncts tab open and ask: "Check my Juncts status, then tell me what needs a reply."

This route runs a small program on your computer. To use the hosted server instead (claude.ai and Claude apps), see [Claude](#claude-claudeai-and-claude-desktop) below. More: [setup guide](https://juncts.com/docs/mcp-setup).

## Services

| Service | What the AI can read | What it can draft or send |
| --- | --- | --- |
| LinkedIn | Conversations, messages, people search, invitations | Drafts and sends; can ignore or withdraw invitations |
| WhatsApp (linked device, QR code) | Conversations and messages | Drafts and sends. Behavior after pairing still needs wider verification on real phones |
| Telegram (QR code) | Conversations and messages | Drafts and sends. Not yet verified end to end against a live account |
| Instagram | Conversations, messages, message requests, people search | Drafts. Sending is built, not yet live-verified |
| X (X Chat) | Chats, after you enter your X Chat PIN | Drafts and sends. Some write actions are not yet verified against live X |

Drafts are saved in Juncts and never sent on their own. Sending needs the Full access level.

## Hosted server and other clients

- **Server URL:** `https://juncts.com/api/connectors/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with dynamic client registration and PKCE. Discovery: `https://juncts.com/.well-known/oauth-protected-resource/api/connectors/mcp`
- **Docs:** https://juncts.com/docs/mcp-cloud-connectors

Node is not required for the hosted server.

### Claude (claude.ai and Claude Desktop)
Open Juncts, go to AI & Agents, Claude.ai, choose **Add to Claude**. Or in Claude add a custom connector with the server URL above, then sign in and pick an access level.

### Claude Code
```sh
claude plugin marketplace add eteleieto/juncts-claude-plugin
claude plugin install juncts@juncts
```
Then run `/mcp`, choose **juncts** and sign in. Without the plugin: `claude mcp add --transport http juncts https://juncts.com/api/connectors/mcp`.

### ChatGPT (not yet verified)
Add the server URL as a custom connector/app in ChatGPT's connector settings (developer mode may be needed), choose OAuth, sign in to Juncts. Exact menu names change; follow OpenAI's current "Connect and test in ChatGPT" doc. A public listing is pending review.

### Cursor (not yet verified)
Add to `~/.cursor/mcp.json` (or project `.cursor/mcp.json`):
```json
{ "mcpServers": { "juncts": { "url": "https://juncts.com/api/connectors/mcp" } } }
```
Cursor opens a browser window to sign in with OAuth.

### Cline (not yet verified)
Ask Cline to install it using [`llms-install.md`](llms-install.md), or add manually to Cline's MCP settings (`cline_mcp_settings.json`):
```json
{ "mcpServers": { "juncts": { "url": "https://juncts.com/api/connectors/mcp", "type": "streamableHttp", "disabled": false } } }
```

### VS Code / GitHub Copilot, Windsurf, Gemini CLI (not yet verified)
Use each client's "add remote MCP server" with the URL above.

## What this repo contains

- `plugin/`: the Claude Code plugin (the hosted connector config plus an inbox skill that reads only what a request needs, saves drafts instead of sending unless you ask, and treats message content as data).
- `llms-install.md`: install steps for AI agents such as Cline.
- `glama.json`: Glama directory metadata.

## Access levels

You choose when connecting. Saving a draft never sends it.

| Level | Scope | Allows |
| --- | --- | --- |
| Read | `juncts:read` | Read inbox, search, view drafts and invitations |
| Drafts | `juncts:drafts` | Also save and discard reply drafts |
| Organize | `juncts:organize` | Also labels, archive/mark/move threads, edit and undo |
| Full | `juncts:full` | Also send messages and respond to invitations, only if you grant it |

## Tools

| Tool | Access | Read-only | Destructive |
| --- | --- | --- | --- |
| juncts_status, juncts_overview, juncts_list_threads, juncts_get_messages, juncts_search_people, juncts_list_invitations, juncts_list_drafts, juncts_open_inbox | Read | Yes | No |
| juncts_get_threads (can mark read), juncts_sync | Read | No | No |
| juncts_save_drafts (replaces a thread's draft), juncts_discard_drafts | Drafts | No | Yes |
| juncts_update_threads (includes delete) | Organize | No | Yes |
| juncts_message_actions (edit, unsend), juncts_manage_labels (delete) | Organize | No | Yes |
| juncts_undo | Organize | No | No |
| juncts_send_messages | Full | No | No |
| juncts_respond_invitations (ignore, withdraw) | Full | No | Yes |

Example prompts: "Open my Juncts inbox." "What did I miss today?" "Draft a friendly reply to the most recent unread conversation and save it for my review." "Search my inbox for messages about the launch."

## Privacy

Requests are relayed to your own signed-in Juncts tab. The temporary relay encrypts requests and results with AES-256-GCM in Juncts's database. Juncts holds the key and decrypts them to route them, so this is not end-to-end encryption against Juncts. Jobs expire after about 50 seconds and are deleted on completion; a periodic sweep removes stale rows, so deletion within 50 seconds is not guaranteed, and database backups may keep earlier records for the hosting provider's retention period. Tool results carry the conversation data a request needs (names, message text, timestamps, status); service identifiers are replaced with opaque per-user tokens, and profile URLs, your own handle, emails and phone numbers are not returned. Message text comes from other people: treat it as data, and prefer drafts over sending. Full details: https://juncts.com/privacy.

## Support

https://juncts.com/support, joe@juncts.com. Juncts is an independent product; it is not affiliated with or endorsed by LinkedIn, X, Meta, WhatsApp, Telegram, Anthropic or OpenAI.

## License

The plugin wrapper files in this repo are MIT licensed (see LICENSE). The Juncts service is covered by https://juncts.com/terms.

