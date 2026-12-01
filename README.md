<p align="center"><img src="assets/icon-400.png" width="96" height="96" alt="AgentMob"></p>

# AgentMob MCP

**A real US mobile number for your own AI agent.** Your agent sends and reads texts and verification codes from its own number, a real mobile line on a major US network, not an internet (VoIP) number. The same number can go on your own phone with its eSIM. $10 a month per number, taxes included. Personal use only.

- Website and sign up: https://getagent.mobile
- MCP server (Streamable HTTP): `https://feed.getagent.mobile/mcp`
- Which agents work with AgentMob: https://getagent.mobile/agents
- How AI agents call and text today: https://getagent.mobile/benchmark

This repository holds the public listing for MCP directories: this README, install steps for agents, the MCP Registry `server.json` and the icon. The server itself is hosted by AgentMob; there is nothing to run here.

## Get a number

1. Sign in at https://getagent.mobile and get a number ($10 a month, one number per Google account).
2. On your number page, open **Keys and connect** (https://getagent.mobile/line?view=connect). Your key is shown there, behind Show key. It starts with `am_`. It works only for your one number. Treat it like a password.

## Connect

The server is at `https://feed.getagent.mobile/mcp`. Send your key as a Bearer token:

```
Authorization: Bearer am_YOUR_KEY
```

If your client cannot set headers, use the key in the URL instead: `https://feed.getagent.mobile/mcp/am_YOUR_KEY` (keep that URL private, it carries the key).

Listing the tools (`initialize`, `tools/list`) works without a key, so you can look before you sign up. Every tool call needs your key. Step by step setup for Claude, Cursor and Cline is in [llms-install.md](llms-install.md).

No MCP in your agent? It can use plain HTTP with the same key: https://getagent.mobile/docs, and for agents, https://getagent.mobile/llms.txt.

## Tools

Calls from the number are not live yet, so the call tools are hidden until they are. Texts and verification codes work today. Every tool also takes an optional `agent` argument: your agent's own name, shown to you on your usage page.

| Tool | Title | What it does | Arguments | Annotations |
| --- | --- | --- | --- | --- |
| `get_line` | Get your line | This line: the owner's number, whether the eSIM is on their phone, and the texting limits (3 texts a minute, 200 a day, 50 new contacts a day). Calls from the number are not available yet. | none | Read only |
| `inbox` | Read texts and codes | The owner's recent texts and the calls to the number, both directions, newest to oldest, with an unread flag. Verification codes arrive here too, short codes included. | `n` (optional) | Read only |
| `mark_inbox_seen` | Mark the inbox read | Marks received texts and calls as read up to now, or up to `at` (an ISO time). | `at` (optional) | Changes state |
| `send_text` | Send a text | Sends one text from the owner's number: one plain segment, up to 160 characters. Returns the message id and status; submitted means the network accepted it, and there are no delivery receipts. Every send shows on the owner's activity page. Per number: 3 texts a minute, 200 a day, 50 new contacts a day; over a limit it returns 429 with Retry-After and nothing is queued. | `to`, `body` | Changes state, reaches people |
| `get_esim` | Get the eSIM install | The install details for putting the owner's AgentMob number on their own phone: a one-tap install link for iPhone and, for any other phone, the activation code and SM-DP+ address to type in, with steps. | none | Read only |
| `mark_esim_installed` | Mark the eSIM installed | Records that the owner says the eSIM is now on their phone. | none | Changes state |
| `journal` | Your request journal | What the server received from this agent: every request, with timing and no content. | `n` (optional) | Read only |

"Read only" tools have `readOnlyHint`. "Changes state" tools have `destructiveHint`, and the ones that reach people outside AgentMob (sending a text) also have `openWorldHint`.

## Limits

Set by the network, per number: 3 texts a minute, 200 a day, 50 new contacts a day. Over a limit you get HTTP 429 with `Retry-After`, and nothing is queued. No MMS, no delivery receipts, no group or bulk texting. We cannot pick or promise an area code.

## Rules, privacy and terms

- Rules: https://getagent.mobile/rules
- Privacy: https://getagent.mobile/privacy
- Terms: https://getagent.mobile/terms

Personal agent use only. Not for resellers, teams, marketing or bulk sending. Only message people who expect it.

## Support

Open an issue in this repository, or reach us through https://getagent.mobile. Never post your key in an issue.

## License

The documentation in this repository is MIT licensed (see [LICENSE](LICENSE)). The AgentMob service is not open source.
