# AdSignal MCP Server (`https://adsignal.dev`)

Find ad-active businesses, teardown Meta/Google/TikTok funnels, and verify decision-makers.

- **Website & Live Sandbox:** https://adsignal.dev
- **Streamable HTTP MCP Endpoint:** `https://adsignal.dev/mcp`
- **Agent Docs (`llms.txt`):** https://adsignal.dev/llms.txt
- **Agent Skill (`SKILL.md`):** https://adsignal.dev/SKILL.md
- **OpenAPI 3.1 Spec:** https://adsignal.dev/openapi.json

## Connect in 10 Seconds (Streamable HTTP MCP)

Mint a free 50-credit developer trial key (or fund prepaid USD credits with no monthly seat subscription) at **https://adsignal.dev**, then add to Claude Code, Cursor, Codex, or Windsurf:

```json
{
  "mcpServers": {
    "adsignal": {
      "type": "http",
      "url": "https://adsignal.dev/mcp",
      "headers": {
        "Authorization": "Bearer as_live_YOUR_API_KEY"
      }
    }
  }
}
```

## Local Stdio Bridge (Claude Desktop)

```json
{
  "mcpServers": {
    "adsignal": {
      "command": "node",
      "args": ["/path/to/adsignal-mcp/index.mjs"],
      "env": {
        "ADSIGNAL_API_KEY": "as_live_YOUR_API_KEY"
      }
    }
  }
}
```

## License

MIT
