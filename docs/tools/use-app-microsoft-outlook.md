
Work with the user's connected Microsoft Outlook account.

## Parameters

**tool_name** `string` *required*

Exact tool name returned by `list_app_tools`.

**configured_props** `object` *required*

The configured props for the action (e.g., `{"to": "team@example.com", "subject": "Subject", "body": "Body"}`)

**download_path** `string`

Optional absolute path to save downloaded file. Falls back to configured_props\["filename"].

**email** `string`

Optional email address to select a specific connected account.
