
Send a message to the user via Discord.

## Parameters

**message** `string` *required*

The text content. Must be non-empty.

**reply_to_message_id** `string`

Optional Discord message ID to reply to. Omit for default reply behavior.

**thread_id** `string`

Optional Discord thread ID to send into. Overrides channel_id/current context destination.

**channel_id** `string`

Optional Discord channel ID to send into when not targeting a thread.
