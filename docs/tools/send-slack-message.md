
Send a message to the user via Slack.

## Parameters

**message** `string` *required*

The text content (Slack mrkdwn). May be empty when media_files is provided.

**thread_id** `string`

Optional Slack thread_ts to send into. Overrides channel_id/current context destination.

**channel_id** `string`

Optional Slack channel ID to send into when not targeting a thread.

**media_files** `string[]`

Absolute file paths to send as file attachments (e.g., \["/home/workspace/Images/chart.png"]).
