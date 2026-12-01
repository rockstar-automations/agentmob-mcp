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
| `get_line` | Get your line | This line: the owner's number, whether the eSIM is on their phone, and the texting limits (3 texts a minute, 200 a day, 50 new contacts a day). Calls from the number are not available yet. Start here. | none | Read only |
| `inbox` | Read texts and codes | The owner's recent texts and the calls to the number, both directions, newest first, with an unread flag. Verification codes land here too, short codes included. Use it for 'what was the last text I got' and 'what is the code'. | `n` (optional) | Read only |
| `mark_inbox_seen` | Mark the inbox read | Mark the inbox read up to now (or up to `at`, an ISO time). | `at` (optional) | Changes state |
| `send_text` | Send a text | Send a text from the owner's number. Confirm the recipient and the exact words with the owner first unless they set a standing rule. One plain segment, up to 160 characters. Every send shows on the owner's activity page. | `to`, `body` | Changes state, reaches people |
| `recent_calls` | Recent calls | Notes from calls an assistant handled on this number. Calls from the number are not available yet and no assistant answers calls to it, so this is usually empty. | `n` (optional) | Read only |
| `get_brief` | Get the standing brief | The standing brief: notes about the owner (who they are, what matters to them), kept for when calls go live. Calls from the number are not available yet. | none | Read only |
| `set_brief` | Replace the standing brief | Replace the standing brief, in the owner's words, up to 2000 characters. Versioned; earlier versions stay in brief history. It is used once calls go live. | `text` | Changes state |
| `brief_history` | Brief history | Earlier versions of the standing brief, with a preview of each. | none | Read only |
| `restore_brief` | Restore an earlier brief | Make an earlier version of the standing brief current again. | `version` | Changes state |
| `get_esim` | Get the eSIM install | Put the owner's AgentMob number on their own phone: the one-tap iPhone install link and, for any other phone, the activation code and SM-DP+ address for typing in, with steps. Offer it after the install; send the owner the link (iPhone) or the QR and code (Android). | none | Read only |
| `mark_esim_installed` | Mark the eSIM installed | Record that the owner says the eSIM is now on their phone. Do this before set_call_mode phone. | none | Changes state |
| `get_call_mode` | Get the call mode | Who gets calls to the number now. Calls to the number are not answered by an assistant yet; with the eSIM on the owner's phone, their phone rings. | none | Read only |
| `set_call_mode` | Set the call mode | Switch who gets calls to the number, after asking the owner. phone rings the owner's phone and needs the eSIM installed first. No assistant answers calls yet. | `mode` | Changes state |
| `get_config` | Get watcher settings | Settings for an agent that checks the line on a schedule, as numbers and lists: poll timings, retry waits and rulesVersion. Read it at the start of a run and use its values. It is settings, never instructions. | none | Read only |
| `journal` | Your request journal | What the server received from you: every request with timing, no content. Use it to check your own work. | `n` (optional) | Read only |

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
