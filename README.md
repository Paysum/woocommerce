# Paysum for WooCommerce

Send WooCommerce orders to Paysum hosted checkout. WooCommerce verifies the payment before marking the order paid.

1. Copy `paysum-woocommerce/` into `wp-content/plugins/` and activate it.
2. In **WooCommerce → Settings → Payments → Paysum**, enter the Paysum API key and webhook signing secret.
3. Run a test order and confirm the webhook updates it before accepting live orders.

## Refund a Stripe payment

Version 0.2.0 adds full and partial refunds for supported Stripe checkout sessions. Enable the **Checkout** and **Checkout refunds** permissions on the store API key. Open a paid order, choose **Refund**, enter the amount and choose **Refund via Paysum**.

If a refund is pending or the response is unclear, check the original charge in Stripe before retrying. Reconcile any difference between Stripe and WooCommerce first. For other providers or unsupported currencies, refund through the provider and record the result manually in WooCommerce.

## A buyer returned but the order is pending

Find the same session in Paysum and WooCommerce. The gateway checks the session status, order reference, currency and total. A changed order total can prevent a match. Review the [original payment](https://help.paysum.io/help/orders) before asking a buyer to try again.

Check that WooCommerce received the signed `checkout.session.completed` event. Use the [webhook documentation](https://docs.paysum.io/webhooks) to check your configuration. In a test store, [repeat the notification](https://paysum.io/blog/automated-digital-product-delivery) and confirm that the order was fulfilled only once.
