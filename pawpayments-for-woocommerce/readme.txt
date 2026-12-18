=== PawPayments for WooCommerce ===
Contributors: pawpayments
Tags: cryptocurrency, payment, bitcoin, ethereum, usdt, crypto
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
WC requires at least: 7.0
WC tested up to: 11.2
Stable tag: 2.2.0
License: MIT

Accept cryptocurrency payments in your WooCommerce store via PawPayments.

== Description ==

PawPayments for WooCommerce allows you to accept cryptocurrency payments including Bitcoin, Ethereum, USDT, and many more.

Features:
* Easy setup — just add your API key
* Customer chooses cryptocurrency on the PawPayments paywall
* Automatic order status updates via webhooks
* Prices in your store currency when PawPayments supports it (USD, EUR, GBP and the other fiat currencies listed at https://docs.pawpayments.com/overview) — the gateway is hidden for any other shop currency
* Works with the Checkout block (default since WooCommerce 8.3) and the classic checkout
* Idempotent webhook processing

== Installation ==

1. Upload the `pawpayments-for-woocommerce` folder to `/wp-content/plugins/`
2. Activate the plugin through the 'Plugins' menu in WordPress
3. Go to WooCommerce → Settings → Payments → PawPayments
4. Enter your API key from the PawPayments merchant dashboard
5. Save changes

Note: This plugin does not support permanent deposit addresses. For topup/wallet functionality, integrate directly with the PawPayments API.

== Changelog ==

= 2.2.0 =
* A signed notification whose body is not a JSON object is answered 400; it was an error 500, which the sender retried.
* Bundled PHP SDK 2.2.0.

= 2.1.1 =
* Works with the Checkout block, the default checkout of new stores.
* An order is completed only by a payment for its own PawPayments invoice, in the order's currency and for its total.
* An invoice that expires after a partial payment keeps the order open with a note, instead of cancelling it.
* The gateway is hidden when the store currency is not supported.

= 2.0.3 =
* An underpaid invoice stays open, so the customer can pay the rest.

= 2.0.1 =
* Bundled PHP SDK 2.0.1.

= 2.0.0-p1 =
* Bundled PHP SDK 2.0.0-p1.

= 2.0.0 =
* Rewrite for PawPayments API v2 on the shared PHP SDK, with HPOS support.
