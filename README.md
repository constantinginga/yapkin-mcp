<p align="center"><img src="icon.png" width="96" alt="Yapkin"></p>

# Yapkin MCP server

The official remote [Model Context Protocol](https://modelcontextprotocol.io) server for **[Yapkin](https://yapkin.app)**, the language-learning app for Spanish, French, German, Italian, Portuguese and Japanese.

Ask your AI assistant to save a word or phrase you just learned as a Yapkin flashcard, look through your deck, or check how many cards are due. The cards show up in your reviews in the Yapkin app.

- **Endpoint:** `https://mcp.yapkin.app/mcp` (Streamable HTTP)
- **Auth:** OAuth 2.1 with PKCE and dynamic client registration. You sign in with your Yapkin account and approve the connection. No API key to copy.
- **Docs:** https://yapkin.app/developers
- **Official MCP Registry:** `app.yapkin/yapkin`

This repository holds listing metadata and setup instructions only. The server is hosted by Yapkin; there is nothing to install or run.

## Tools

| Tool | What it does | Read only |
| --- | --- | --- |
| `get_my_courses` | The course you're studying now and every course you can use. | Yes |
| `save_flashcard` | Saves a word or phrase (in the language you're learning) with its English meaning. Saving one you already have changes nothing. | No |
| `list_flashcards` | Your flashcards, soonest due first, with how well you know each one. | Yes |
| `get_due_flashcards` | How many cards are due to review right now. | Yes |

## Example prompts

- "Save *me gustaría* to my Yapkin flashcards, it means *I would like*."
- "Quiz me on five of my Yapkin flashcards."
- "How many Yapkin cards do I have due today?"

## Connect

### Claude (claude.ai, Desktop)

Settings > Connectors > Add custom connector, then paste `https://mcp.yapkin.app/mcp`.

### Claude Code

```bash
claude mcp add --transport http yapkin https://mcp.yapkin.app/mcp
```

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "yapkin": { "url": "https://mcp.yapkin.app/mcp" }
  }
}
```

### VS Code

```json
{
  "servers": {
    "yapkin": { "type": "http", "url": "https://mcp.yapkin.app/mcp" }
  }
}
```

### Gemini CLI

```bash
gemini extensions install https://github.com/constantinginga/yapkin-mcp
```

### Hermes Agent

This repository is also a portable Agent Plugin (`plugin.json`, `mcp.json` and a `yapkin` skill). Hermes needs MCP support; with a pip install that is the `mcp` extra (`pip install "hermes-agent[mcp]"`).

```bash
hermes plugins install yapkin          # from the Hermes plugin catalog
# or: hermes plugins install constantinginga/yapkin-mcp
hermes plugins enable yapkin
```

Then add the server with OAuth to `~/.hermes/config.yaml` and sign in with your Yapkin account:

```yaml
mcp_servers:
  yapkin:
    url: "https://mcp.yapkin.app/mcp"
    auth: oauth
```

```bash
hermes mcp login yapkin
hermes mcp test yapkin
```

What it does: adds one hosted MCP server, `https://mcp.yapkin.app/mcp`. The words and meanings you save are sent to Yapkin over HTTPS. Sign-in is OAuth in your browser and Hermes stores the token; no API key is kept in the plugin. It runs no shell commands, starts no local processes and reads no files outside the plugin.

### ChatGPT (developer mode), Windsurf, Cline and others

Add a remote MCP server with the URL `https://mcp.yapkin.app/mcp`. Clients without remote support can use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote):

```json
{
  "mcpServers": {
    "yapkin": { "command": "npx", "args": ["-y", "mcp-remote", "https://mcp.yapkin.app/mcp"] }
  }
}
```

## Plans and limits

A free Yapkin account can save a limited number of flashcards each week. Yapkin Premium raises the limits and unlocks review tools. See https://yapkin.app/developers.

## Privacy and support

- Privacy policy: https://yapkin.app/privacy
- Support: contact@yapkin.app
- You can disconnect an assistant at any time from Settings > API keys at https://learn.yapkin.app.

## License

The contents of this repository (README and metadata) are MIT licensed. The Yapkin app and service are proprietary.
