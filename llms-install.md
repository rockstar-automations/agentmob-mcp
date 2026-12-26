# Installing AgentMob MCP (for agents)

These are the steps for an agent (for example Cline) to connect a user's AgentMob number. AgentMob is a remote MCP server: there is nothing to install or run locally.

## 1. Get the key from the user

AgentMob needs the user's own key. You cannot create one yourself.

1. Ask the user to sign in at https://getagent.mobile and get a number, if they have not already ($10 a month, one number per Google account, personal use only).
2. Ask them to open **Keys and connect** on their number page: https://getagent.mobile/line?view=connect. The key is shown there, behind Show key. It starts with `am_`.
3. Ask them to give you the key through your app's own secure way to enter a token or secret, if it has one, rather than pasting it into the chat. Never put the key in a text message, a log, an issue or a file that is shared.

## 2. Add the server

- URL: `https://feed.getagent.mobile/mcp`
- Transport: Streamable HTTP
- Header: `Authorization: Bearer am_YOUR_KEY`

If the client cannot send headers, use `https://feed.getagent.mobile/mcp/am_YOUR_KEY` as the URL instead, with no header. That URL carries the key, so keep it private.

### Claude Code

```
claude mcp add --transport http agentmob https://feed.getagent.mobile/mcp --header "Authorization: Bearer am_YOUR_KEY"
```

Then run `/mcp` in Claude Code: AgentMob shows as connected.

### Claude Desktop

Settings, Connectors, Add custom connector:

- Name: `AgentMob`
- URL: `https://feed.getagent.mobile/mcp/am_YOUR_KEY`

(Custom connectors take a URL only, so the key goes in the URL.)

### Cursor

In `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "agentmob": {
      "url": "https://feed.getagent.mobile/mcp",
      "headers": {
        "Authorization": "Bearer am_YOUR_KEY"
      }
    }
  }
}
```

### Cline

In Cline's MCP settings (`cline_mcp_settings.json`):

```json
{
  "mcpServers": {
    "agentmob": {
      "type": "streamableHttp",
      "url": "https://feed.getagent.mobile/mcp",
      "headers": {
        "Authorization": "Bearer am_YOUR_KEY"
      },
      "disabled": false
    }
  }
}
```

### Any other MCP client

Any client that speaks Streamable HTTP: the URL above, with the key as `Authorization: Bearer`.

## 3. Check it works

1. Call `get_line`. It returns the user's number, whether its eSIM is on their phone, and the texting limits.
2. Tell the user it is connected, and which number it is.
3. Pass your own product name in the `agent` argument of every tool (lowercase letters and digits, for example `cline`), so the user sees which agent did what.
4. Ask the user for a number to send a test text to (their own phone is best), confirm the words with them, and send it with `send_text`. A success means the network accepted it; there are no delivery receipts, so ask the user whether it arrived.

## Rules for the agent

- Only text people the user asks you to, with the words they give you. Confirm the number and the words first.
- One recipient at a time. No bulk or marketing texts. If anyone replies STOP, never text them again.
- 3 texts a minute, 200 a day, 500 a month, 50 new contacts a day. A 429 means wait for `Retry-After`; nothing is queued.
- Calls from the number need the user's own voice agent connected with `set_voice_box`. You start the call with `place_call` but cannot speak on it. If none is connected, say so and offer to text instead. Confirm the number with the user before you call.
- Read texts and verification codes with `inbox`. Nothing notifies you when a text arrives, so check when the user asks, and while waiting for a code, check every 15 seconds for up to 3 minutes.

More: https://getagent.mobile/docs and https://getagent.mobile/llms.txt
