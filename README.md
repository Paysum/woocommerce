# PaySum for WooCommerce

Send WooCommerce orders to PaySum hosted checkout. WooCommerce verifies the payment before marking the order paid.

1. Copy `paysum-woocommerce/` into `wp-content/plugins/` and activate it.
2. In **WooCommerce → Settings → Payments → PaySum**, enter the PaySum API key and webhook signing secret.
3. Run a test order and confirm the webhook updates it before accepting live orders.
