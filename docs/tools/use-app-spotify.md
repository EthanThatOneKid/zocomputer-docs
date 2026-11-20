
Use a tool to work with the user's connected Spotify account.

## Parameters

**tool_name** `string` *required*

Exact tool name from `list_app_tools`, or "spotify-search" to search for music

**configured_props** `object` *required*

Props for the action. For search: `{"type": "track|album|artist|playlist"}`. For actions: see list_app_tools

**search_query** `string`

Search string (required when tool_name="spotify-search"), e.g., "Drake Hotline Bling"
