# Trawl MCP

Claude often can't open a Reddit thread, a LinkedIn post or a page of Google reviews. Trawl is a hosted MCP server that reads the public page and gives your agent the text with links. It covers Reddit, LinkedIn, YouTube, X, Instagram, TikTok and Google Maps. It never asks for your social logins, and it can't post. Free plan: 1,000 credits a month for eligible accounts, no card. Paid plans start at $9 a month.

## Connect

Use one setup method. The Streamable HTTP URL is `https://mcp.trawlmcp.com`.
Sign in to Trawl when prompted. Ask your agent to run `account` to check the connection for free.

[Setup guide](https://trawlmcp.com/setup?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp)

### Claude app

[Add Trawl to Claude](https://trawlmcp.com/sign-up?return=app&app=claude-app&utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp): sign in to Trawl, then Claude opens with the name and address filled in.

By hand: open Customize → Connectors → Add custom connector. Enter **Trawl MCP** and
`https://mcp.trawlmcp.com`. Choose **Sign in now**, then enable Trawl in your chat.

### Claude Code

```sh
claude mcp add --transport http trawl https://mcp.trawlmcp.com
```

Run `/mcp`, select `trawl` and choose **Authenticate**.
If you already use [Trawl skills](https://github.com/Artesiana/trawl-skills), its Claude Code plugin includes this connection. Skip the command and this repo's standalone plugin.

### Cursor

[Add Trawl to Cursor](https://trawlmcp.com/sign-up?return=app&app=cursor&utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp): sign in to Trawl, then Cursor asks to install the server.

Or use the Cursor plugin in this repository, or the manual entry below.

Merge this into `~/.cursor/mcp.json` and sign in from MCP settings.

```json
{"mcpServers":{"trawl":{"url":"https://mcp.trawlmcp.com"}}}
```

### Codex CLI

```sh
codex mcp add trawl --url https://mcp.trawlmcp.com
codex mcp login trawl
```

### ChatGPT

On the web, choose Plugins → + → Add custom MCP server. Enter **Trawl MCP** and
`https://mcp.trawlmcp.com`. Choose **OAuth**, review the permissions and select **Create as a plugin**.

### VS Code

[Add Trawl to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522trawl%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fmcp.trawlmcp.com%252F%2522%257D), then click **Install**.

By hand: run **MCP: Add Server** from the Command Palette, select **HTTP**, paste
`https://mcp.trawlmcp.com` and name the server `trawl`.

### Windsurf

In Devin Desktop, run these commands or sign in under Customize → MCPs.

```sh
devin mcp add -s user trawl https://mcp.trawlmcp.com
devin mcp login trawl
```

### Gemini CLI

```sh
gemini mcp add --transport http -s user trawl https://mcp.trawlmcp.com
```

Start Gemini CLI and run `/mcp auth trawl`. Or install this repository as an extension:

```sh
gemini extensions install https://github.com/Artesiana/trawl-mcp
```

### Cline CLI

```sh
cline mcp add --transport streamable-http trawl https://mcp.trawlmcp.com --yes
```

### Replit

[Add Trawl to Replit](https://replit.com/integrations?mcp=eyJkaXNwbGF5TmFtZSI6IlRyYXdsIiwiYmFzZVVybCI6Imh0dHBzOi8vbWNwLnRyYXdsbWNwLmNvbS8ifQ==), then sign in.

### Hermes Agent

```sh
hermes mcp add trawl --url https://mcp.trawlmcp.com --auth oauth
```

### REST API

With your API key in the `TRAWL_API_KEY` environment variable, check your account.

```sh
curl -fsS -H @- https://mcp.trawlmcp.com/v1/account <<HEADER
Authorization: Bearer $TRAWL_API_KEY
HEADER
```

## Tools

- Profiles and posts: `read_profile`, `list_posts`, `read_post`, `search_posts`
- YouTube transcripts and LinkedIn jobs: `read_transcript`, `search_jobs`
- Google Maps: `read_reviews`, `search_places`
- Balance and limits: `account`
- A note to the Trawl team, after asking you: `send_feedback`
- A private page with findings you want to share, which you publish yourself: `share_result`

[Docs](https://trawlmcp.com/docs?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp) · [OpenAPI](https://mcp.trawlmcp.com/openapi.json) · [Pricing](https://trawlmcp.com/pricing?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp) · [Benchmark](https://trawlmcp.com/benchmark?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp) · [Status](https://trawlmcp.com/status?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp) · [Privacy](https://trawlmcp.com/privacy?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp)

## About this repository

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.trawlmcp%2Ftrawl/versions/latest) · `com.trawlmcp/trawl` (v1.0.1)

The [MIT license](LICENSE) covers the wrapper, documentation and manifests in this repository. The hosted service is separate.

[Trawl MCP](https://trawlmcp.com/?utm_source=github&utm_medium=directory&utm_campaign=trawl-mcp) · Artesiana GmbH, Mainz, Germany · [Support and security reports](mailto:support@trawlmcp.com)
