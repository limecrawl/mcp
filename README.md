<p align="center">
  <a href="https://limecrawl.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/limecrawl-logo-on-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="assets/limecrawl-logo.svg">
      <img alt="Limecrawl" src="assets/limecrawl-logo.svg" width="320">
    </picture>
  </a>
</p>

<p align="center"><strong>Public data, minus the scraping.</strong><br>
No card needed · Failed calls cost nothing · <a href="https://limecrawl.com">limecrawl.com</a></p>

# Limecrawl MCP server

Public data from TikTok, Instagram, YouTube, Reddit, X, Threads, Bluesky, Pinterest, Twitch, Truth Social, link-in-bio
pages, search engines and the Meta Ad Library, as JSON, for Claude, ChatGPT, Cursor, VS Code and any MCP client.

**Server URL:** `https://api.limecrawl.com/mcp` (Streamable HTTP). You sign in with OAuth when your app asks: you
choose the workspace, and the connection appears under API keys, where you can remove it.

## Connect

- **Claude:** Settings → Connectors → Add custom connector → paste the URL.
- **Claude Code:** `claude mcp add --transport http limecrawl https://api.limecrawl.com/mcp`
- **ChatGPT, Cursor, VS Code and others:** add a remote MCP server with the URL above.
- **Without a browser** (scripts, n8n, agents): send an API key in the `x-api-key` header instead.

Setup for each app and ready-made prompts: https://limecrawl.com/mcp

## Tools

| Tool | What it does |
|---|---|
| `list_endpoints` | Find an endpoint (about 150, by platform) |
| `describe_endpoint` | Its arguments, price and an example answer |
| `call_endpoint` | Call it and get the JSON answer, with the credits charged |
| `get_request` | Read a long request's result |

Each call costs the credits shown on its endpoint (most cost one). Failed calls cost nothing. New accounts get 100
free credits, no card.

## Skills

Tested workflows that use this server (viral outliers, ad teardowns, influencer shortlists and more):
https://github.com/limecrawl/social-data-skills

## Data and privacy

Public, logged-out data only. Privacy policy: https://limecrawl.com/privacy · Terms: https://limecrawl.com/terms ·
Contact: hello@limecrawl.com

---

<p align="center"><a href="https://limecrawl.com"><strong>Limecrawl</strong></a> · Public data, minus the scraping.</p>
