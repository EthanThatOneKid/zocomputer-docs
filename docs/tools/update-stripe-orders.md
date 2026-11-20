
Update the fulfillment status of one or more orders.

## Parameters

**order_ids** `string[]` *required*

List of order IDs to update (database record IDs)

**fulfillment_status** `string` *required*

New status - either "fulfilled" or "pending"

**testmode** `boolean` (default: false)

Use test mode (default: false)
