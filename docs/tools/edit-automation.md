
Edit an existing automation's title, instruction, schedule, preferred communication channel, or model.

Automations run on a schedule with an instruction. The automation runs the instruction at the scheduled time. The automation runner is Zo (another instance of yourself, with all the same tools, running on the same computer). Keep this in mind when writing the instruction: it should be specific, detailed, reference specific files, directories, and tools, and include all the context, examples, and nudges needed to give it the best chance of successfully completing the task. delivery_method is the user's preferred communication channel for routine messages about the run; it does not force every run to send a message. Zo emails the user if the automation fails, including when delivery_method is None.

## Parameters

**automation_id** `string` *required*

The unique identifier of the automation to modify

**title** `string`

Optional. New display title for the automation. Omit to keep unchanged.

**instruction** `string`

Optional. The new instruction text to replace the existing one. Omit to keep unchanged.

**rrule** `string`

Optional. New RFC 5545 RRULE string (bare RRULE without DTSTART or TZID — system adds these automatically). Omit to keep unchanged.

**delivery_method** `string`

Optional preferred communication channel for routine messages. 'email', 'sms', 'telegram', 'slack', 'discord', or 'none' to clear. Failure alerts are emailed even when this is 'none'. Omit to keep unchanged.

**model** `string`

Optional model ID. Call tool_docs('create_automation') or tool_docs('edit_automation') to see available model IDs. User-specific BYOK model IDs in the format 'byok:your_config_id' are also accepted.

**active** `string`

Optional. True to resume a paused task, False to pause it. Omit to keep unchanged.
