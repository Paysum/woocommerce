# PaySum for WooCommerce

Send WooCommerce orders to PaySum hosted checkout. WooCommerce verifies the payment before marking the order paid.

1. Copy `paysum-woocommerce/` into `wp-content/plugins/` and activate it.
2. In **WooCommerce → Settings → Payments → PaySum**, enter the PaySum API key and webhook signing secret.
3. Run a test order and confirm the webhook updates it before accepting live orders.

## A buyer returned but the order is pending

Find the same session in Paysum and WooCommerce. The gateway checks the session status, order reference, currency and total. A changed order total can prevent a match. Review the [original payment](https://help.paysum.io/help/orders) before asking a buyer to try again.

Check that WooCommerce received the signed `checkout.session.completed` event. Use the [webhook documentation](https://docs.paysum.io/webhooks) to check your configuration. In a test store, [repeat the notification](https://paysum.io/blog/automated-digital-product-delivery) and confirm that the order was fulfilled only once.
