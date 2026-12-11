# AdSignal MCP Server (`https://adsignal.dev`)

[![anthonymorey/adsignal-mcp MCP server](https://glama.ai/mcp/servers/anthonymorey/adsignal-mcp/badges/score.svg)](https://glama.ai/mcp/servers/anthonymorey/adsignal-mcp)

Find ad-active businesses, teardown Meta/Google/TikTok funnels, and verify decision-makers.

- **Website & Live Sandbox:** https://adsignal.dev
- **Streamable HTTP MCP Endpoint:** `https://adsignal.dev/mcp`
- **Official MCP Registry ID:** `dev.adsignal/adsignal`
- **Agent Docs (`llms.txt`):** https://adsignal.dev/llms.txt
- **Agent Skill (`SKILL.md`):** https://adsignal.dev/SKILL.md
- **OpenAPI 3.1 Spec:** https://adsignal.dev/openapi.json

## Glama MCP Server Listing & Online Inspector

View **[AdSignal MCP Server on Glama](https://glama.ai/mcp/servers/anthonymorey/adsignal-mcp)** to:

- browse the server's tool definitions, schemas, and quality score
- test the server online before installing using the [Glama MCP Inspector](https://glama.ai/mcp/inspector)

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


## Ready-to-Import n8n Workflow & Partner Program

- **n8n Workflow JSON:** [`templates/adsignal-workflow.n8n.json`](templates/adsignal-workflow.n8n.json) (also at https://adsignal.dev/templates)
- **Sample Output CSV:** [`templates/adsignal-sample.csv`](templates/adsignal-sample.csv)
- **30% Recurring Partner Program:** Agencies, creators & community owners earn 30% recurring on every credit pack at https://adsignal.dev/partners
