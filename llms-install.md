# Installing The Product Museum MCP Server in Cline

This is a hosted **Remote Streamable HTTP** MCP v2.0 server (`https://theproductmuseum.com/mcp`). No local install, Node runtime, or API key is required.

## Automatic Configuration (`cline_mcp_settings.json`)

Add the following entry to `mcpServers` in Cline's MCP settings:

```json
{
  "mcpServers": {
    "the-product-museum": {
      "url": "https://theproductmuseum.com/mcp",
      "type": "streamableHttp",
      "disabled": false,
      "autoApprove": [
        "list_launches",
        "get_launch",
        "list_categories",
        "get_profile",
        "search_launches",
        "get_weekly_board",
        "get_museum_exhibits",
        "list_comments",
        "get_comment_thread"
      ]
    }
  }
}
```

## Authentication
- All 9 public discovery and comments tools work immediately with zero authentication.
- Maker Launch Studio tools authenticate automatically via OAuth 2.1 + PKCE (`/.well-known/oauth-protected-resource`).
