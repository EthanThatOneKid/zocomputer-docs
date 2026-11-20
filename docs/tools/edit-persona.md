
Edit fields of an existing persona. Heavily biased toward additive, surgical changes — there is no full-replacement option.

## Parameters

**persona_id** `string` *required*

Identifier of the persona to update.

**name** `string`

New display name, if renaming.

**prompt_edit** `string`

Edit to apply to the prompt. Provide only the changed sections, with '// ... existing content ...' placeholders for unchanged parts. Merged into the existing prompt via LLM. Strongly prefer additive edits.

**edit_instructions** `string`

A short sentence describing what the edit does. Used with prompt_edit.

**image** `string`

New image URL for the avatar, if updating.

**image_hue** `number` (default: -1)

New HSL hue angle (0-360 integer) tinting the chrome Pegasus avatar. Anchors: 0=red, 60=yellow, 120=green, 180=cyan, 240=blue, 300=magenta (wraps at 360). Pass -1 to leave unchanged.

**model** `string`

New AI model ID, if updating. BYOK ('byok:\<config_id>') and ACP ('acp:\<config_id>') model IDs are also accepted.
