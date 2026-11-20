
Search files by content or filename using ripgrep.

## Parameters

**query** `string` *required*

Pattern or fragment to search.

**location** `string` (default: USER)

USER | CONVERSATION | ALL_CONVERSATIONS (default USER).

**case_sensitive** `boolean` (default: true)

If true (default), search is case-sensitive; if false, case-insensitive.

**exclude_pattern** `string`

Glob pattern to exclude (e.g. 'node_modules/\*\*').

**include_pattern** `string`

Glob pattern to include (e.g. '\*\*/\*.py').

**search_kind** `string` (default: content)

'content' or 'filename'.
