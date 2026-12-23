# The Product Museum — Official Remote MCP v2.0 Connector & Gemini CLI Extension

Connect **Antigravity, Claude, Claude Code, ChatGPT, Cursor, VS Code, GitHub Copilot, Cline, OpenAI Codex, or Gemini CLI** directly to **[The Product Museum](https://theproductmuseum.com/)** — a free weekly product launch platform with a walkable 3D Beaux-Arts museum in your browser (32 themed category rooms, 353 frames).

- **Official Remote Endpoint:** `https://theproductmuseum.com/mcp`
- **Transport:** Streamable HTTP (`2025-03-26`)
- **MCP Server Card:** `https://theproductmuseum.com/.well-known/mcp/server-card.json`
- **Setup Guide & Client Snippets:** [https://theproductmuseum.com/mcp/install](https://theproductmuseum.com/mcp/install)
- **Authentication:** Zero authentication for 9 public discovery & comments tools; native **OAuth 2.1 + PKCE (`S256`) + DCR + CIMD** for 10 maker Launch Studio tools (zero API keys required; scheduling stays strictly web-only).

## Quick Install

### Gemini CLI
```bash
gemini extensions install https://github.com/Sam11774/the-product-museum-mcp
```

### Claude Code
```bash
claude mcp add --transport http the-product-museum https://theproductmuseum.com/mcp
```

### Claude / Cursor / Cline / Antigravity (`mcp.json`)
```json
{
  "mcpServers": {
    "the-product-museum": {
      "type": "http",
      "url": "https://theproductmuseum.com/mcp"
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)
```json
{
  "servers": {
    "the-product-museum": {
      "type": "http",
      "url": "https://theproductmuseum.com/mcp"
    }
  }
}
```

### OpenAI Codex (`~/.codex/config.toml`)
```toml
[mcp_servers.the-product-museum]
url = "https://theproductmuseum.com/mcp"
```

## Available Tools (19 Model-Facing Tools + 3 Built-In `skill://` Guides + 1 MCP App)

### Public Discovery (No Auth Required)
- `list_launches` — List paged public launches (`recent` or `top`, optional category room)
- `get_launch` — Fetch teaser summary, maker links, and canonical 2D/3D URLs
- `list_categories` — List all 32 themed 3D museum rooms with live counts
- `get_profile` — Public member gallery card by username
- `search_launches` — Keyword search across publicly launched products
- `get_weekly_board` — Snapshot of this week's Top 10 & last week's Top 3
- `get_museum_exhibits` — Inspect what is currently hanging in the Atrium Grand Frame or any 3D room
- `list_comments` & `get_comment_thread` — Read standing public discussions on a live exhibit

### Launch Studio (OAuth 2.1 + PKCE)
- `get_my_account`, `get_launch_context`, `list_my_launches`, `get_my_launch`, `suggest_launch_weeks`, `submit_mcp_feedback`
- `start_launch`, `update_launch`, `prepare_launch_asset`, `open_launch_editor` (inline 3D Museum Frame preview via `ui://theproductmuseum/launch-preview`)

## Links
- Website: [https://theproductmuseum.com/](https://theproductmuseum.com/)
- 3D Museum: [https://theproductmuseum.com/gallery](https://theproductmuseum.com/gallery)
- MCP Docs: [https://theproductmuseum.com/mcp/install](https://theproductmuseum.com/mcp/install)
- Privacy Policy: [https://theproductmuseum.com/privacy](https://theproductmuseum.com/privacy)
- Terms of Service: [https://theproductmuseum.com/terms](https://theproductmuseum.com/terms)
