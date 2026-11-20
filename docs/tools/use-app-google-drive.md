
Work with the user's connected Google Drive account (includes Google Docs, Sheets, Slides, and Forms).

## Parameters

**tool_name** `string` *required*

Exact tool name returned by `list_app_tools`.

**configured_props** `object` *required*

The configured props for the action (e.g., `{"filePath": "/home/workspace/profile.jpeg", "mimeType": "image/jpeg"}`)

**download_path** `string`

Optional absolute path to save downloaded file. Falls back to configured_props\["filePath"].

**email** `string`

Optional email address to select a specific connected account.
