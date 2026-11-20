
Create a new price for an existing Stripe product.

Optionally creates a payment link.

## Parameters

**product_id** `string` *required*

Existing Stripe product ID (e.g., "prod\_...")

**amount_cents** `number` *required*

Price in cents (e.g., 2500 for \$25.00)

**currency** `string` (default: usd)

Currency code (default: "usd")

**recurring** `object`

For subscriptions, provide interval info (e.g., `{"interval": "month", "interval_count": 1}`)

**create_payment_link** `boolean` (default: true)

Whether to create a payment link for this price (default: true)

**redirect_url** `string`

URL to redirect customer to after payment (mutually exclusive with hosted_confirmation_message)

**hosted_confirmation_message** `string`

Custom message for Stripe's hosted confirmation page (mutually exclusive with redirect_url)

**testmode** `boolean` (default: false)

Use test mode (default: false)
