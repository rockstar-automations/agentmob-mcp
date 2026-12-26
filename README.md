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

The main tools are below; `tools/list` on the server returns the full list. Every tool also takes an optional `agent` argument: your agent's own name, shown to you on your usage page.

| Tool | What it does |
| --- | --- |
| `get_line` | The number, its limits and key check (last 4 characters) |
| `inbox` | Recent texts and calls, newest first. Verification codes sent by text arrive here |
| `mark_inbox_seen` | Mark them read |
| `send_text` | Send one text, one plain segment of up to 160 characters. No delivery receipts |
| `place_call` | Call someone from the number, answered by your own voice agent (see below) |
| `call_status`, `hang_up`, `recent_calls` | Follow, end and list calls |
| `set_voice_box`, `get_voice_box`, `clear_voice_box` | Connect or remove your voice agent |
| `get_esim`, `mark_esim_installed` | Put the same number on your phone |
| `journal` | What the server received from your agent |
| `report_problem` | Send support the exact error |

## Calls

Calls from the number go out through your own voice agent (ElevenLabs Agents, Vapi or Retell), which you connect with `set_voice_box`. Your agent starts the call but is not on it and cannot speak on it. AgentMob has no voice of its own. Calls to the number ring your phone once its eSIM is installed; your agent cannot answer them or hear voicemail. Calls end after 10 minutes at most, and each number has 500 minutes a month.

## Limits

Set by the network, per number: 3 texts a minute, 200 a day, 500 a month, 50 new contacts a day. Over a limit you get HTTP 429 with `Retry-After`, and nothing is queued. No MMS, no delivery receipts, no group or bulk texting. We cannot pick or promise an area code.

## Rules, privacy and terms

- Rules: https://getagent.mobile/rules
- Privacy: https://getagent.mobile/privacy
- Terms: https://getagent.mobile/terms

Personal agent use only. Not for resellers, teams, marketing or bulk sending. Only message people who expect it.

## Support

Open an issue in this repository, or reach us through https://getagent.mobile. Never post your key in an issue.

## License

The documentation in this repository is MIT licensed (see [LICENSE](LICENSE)). The AgentMob service is not open source.
