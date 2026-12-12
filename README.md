# Trawl MCP

**Claude can't open that link. Trawl can.**

Claude can't open LinkedIn, Reddit or Google Maps links. One URL fixes that. Trawl is a hosted MCP server that reads public pages on LinkedIn, X, Instagram, Reddit, YouTube, TikTok and Google Maps. Your agent gets 9 read-only tools: read a Reddit thread with its comments, pull Google Maps reviews, list a company's open LinkedIn jobs, fetch a YouTube transcript. You never hand over social logins or cookies, and Trawl can't post. Free plan: 1,000 credits a month for eligible accounts, no card.

## Connect

Use one setup method. The Streamable HTTP URL is `https://mcp.trawlmcp.com`.
Sign in to Trawl when prompted. Ask your agent to run `account` to check the connection for free.

[Setup guide](https://trawlmcp.com/setup) · [Instructions for agents](https://trawlmcp.com/setup.md)

### Claude app

Open Customize → Connectors → Add custom connector. Enter **Trawl MCP** and
`https://mcp.trawlmcp.com`. Choose **Sign in now**, then enable Trawl in your chat.

### Claude Code

```sh
claude mcp add --transport http trawl https://mcp.trawlmcp.com
```

Run `/mcp`, select `trawl` and choose **Authenticate**.
If you already use [Trawl skills](https://github.com/Artesiana/trawl-skills), its Claude Code plugin includes this connection. Skip the command and this repo's standalone plugin.

### Cursor

Use either the Cursor plugin in this repository or the manual entry below.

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

Run **MCP: Add Server** from the Command Palette, select **HTTP**, paste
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

Start Gemini CLI and run `/mcp auth trawl`.

### Cline CLI

```sh
cline mcp add --transport streamable-http trawl https://mcp.trawlmcp.com --yes
```

### REST API

With your API key in the `TRAWL_API_KEY` environment variable, check your account.

```sh
curl -fsS -H @- https://mcp.trawlmcp.com/v1/account <<HEADER
Authorization: Bearer $TRAWL_API_KEY
HEADER
```

## Tools

- Profiles and posts — `read_profile`, `list_posts`, `read_post`, `search_posts`
- YouTube transcripts and LinkedIn jobs — `read_transcript`, `search_jobs`
- Google Maps — `read_reviews`, `search_places`
- Balance and limits — `account`

[Docs](https://trawlmcp.com/docs) · [OpenAPI](https://mcp.trawlmcp.com/openapi.json) · [Pricing](https://trawlmcp.com/pricing) · [Benchmark](https://trawlmcp.com/benchmark) · [Status](https://trawlmcp.com/status) · [Privacy](https://trawlmcp.com/privacy)

## About this repository

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/com.trawlmcp%2Ftrawl/versions/1.0.0) · `com.trawlmcp/trawl` (v1.0.0)

The [MIT license](LICENSE) covers the wrapper, documentation and manifests in this repository. The hosted service is separate.

[Trawl MCP](https://trawlmcp.com) · Artesiana GmbH, Mainz, Germany · [Support and security reports](mailto:support@trawlmcp.com)
