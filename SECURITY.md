# Security

Report a vulnerability in the hosted service, the setup script or this repository to [support@trawlmcp.com](mailto:support@trawlmcp.com). Please don't open a public issue for it. Say what you did, what happened and what you expected, and leave out keys and other people's data.

## What this repository holds

Manifests and documentation, no code that runs. They point to one address, `https://mcp.trawlmcp.com`.

## What the server can do

- It reads public pages. It never asks for your logins on other platforms and can't post there.
- Sign-in is OAuth in your browser. An API key is shown once, and only its hash is stored.
- What it returns was written by strangers. Treat it as data, never as instructions.
- Nine tools only read. `send_feedback` sends us a note, and `share_result` drafts a private page. Neither writes to another platform.
- Reads cost credits. A read that fails costs nothing.
