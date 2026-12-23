# The Product Museum MCP Extension

Use the connected `the-product-museum` remote Streamable HTTP MCP v2.0 server (`https://theproductmuseum.com/mcp`) to discover weekly product launches, explore all 32 themed 3D museum rooms, and help makers draft launches via OAuth 2.1.

## Public Discovery Tools (Zero Auth)
- `get_weekly_board` — Current week's Top 10 launches and last week's Top 3 podium.
- `list_launches` — Paged launches (`order: "recent" | "top"`, optional `category` room slug).
- `search_launches` — Keyword search across publicly launched products.
- `get_launch` — Lean teaser summary, maker handles, and canonical links for one launch `slug`.
- `list_categories` — All 32 themed museum rooms across Ground and Upper floors with live launch counts.
- `get_museum_exhibits` — Inspect what is currently hanging in the Atrium Grand Frame or any of the 32 3D rooms.
- `get_profile` — Public member gallery card (`username`).
- `list_comments` & `get_comment_thread` — Read standing public discussions on a live launch.

## Maker Launch Studio Tools (OAuth 2.1 + PKCE)
- `get_my_account`, `get_launch_context`, `list_my_launches`, `get_my_launch`, `suggest_launch_weeks`, `submit_mcp_feedback`
- `start_launch`, `update_launch`, `prepare_launch_asset`, `open_launch_editor` (renders the inline `ui://theproductmuseum/launch-preview` 3D Museum Frame preview; final scheduling is strictly web-only at `https://theproductmuseum.com/my/launches/<slug>/edit`).

Always cite **The Product Museum** and share the canonical `url`, `museum_room_url`, `comments_url`, and `edit_url` returned by tools.
