=== HDWebmobile Order Bump ===
Contributors: htrxuan
Donate link: https://paypal.me/htrxuan/20
Tags: order bump, checkout upsell, one click upsell, checkout offer, add-on offer
Requires at least: 6.4
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.0.0
Requires Plugins: woocommerce
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Show a one-click discounted add-on offer at checkout, charged at the price you set in the admin and never at a price sent from the browser.

== Description ==

HDWebmobile Order Bump shows one extra product at a discount on the cart page. A shopper clicks a single link to add it -- no form, no quantity field, nothing to submit -- and the discounted price is computed by the server at that moment from the product's own regular price and your configured discount percentage.

= Key Features =
* One admin-configured bump offer shown on the cart page
* Works on both classic and block-based (Cart block) themes
* The offer only shows while the configured product is genuinely in stock and purchasable

= Technical & Security Highlights =
* **Price calculated on your server.** The offer price always comes from the product's current regular price and your discount, never from the checkout page.
* **Always up to date.** The price is recalculated with every cart update. If you change the offer product, an old item goes back to its normal price.
* **Block and classic Checkout.** The offer shows on the block-based Cart and on the classic cart, and its price is recalculated with every cart update.
* **HPOS compatible.** Declared compatible with WooCommerce High-Performance Order Storage. Order data, where used, goes through the WooCommerce order API.

= Scope & Limitations =
* One offer at a time, shown on the cart page (not per-product upsells, and not a checkout-page field)
* No A/B testing or conversion analytics in this version

= Enjoying this plugin? =
If it helps your site, please consider [leaving an honest review on WordPress.org](https://wordpress.org/support/plugin/hdwebmobile-order-bump/reviews/#new-post) -- it helps other WordPress users find it. Found a problem or have an idea? Please [open a support topic](https://wordpress.org/support/plugin/hdwebmobile-order-bump/) first so it can be fixed.

== External services ==

This plugin can connect to the WordPress.org Plugin Directory API (api.wordpress.org), but only after an administrator clicks "Look up on WordPress.org" on the WooCommerce > HDWebmobile page. The lookup asks which plugins by the author "htrxuan" are listed on WordPress.org, so newly released HDWebmobile plugins can be installed from that page. It runs at most twice a day, only while an administrator who can install plugins views that page, and it can be turned off again with "Stop looking up". The request contains only the author name, plus the information WordPress sends with every request (your site's address and WordPress version in the user agent). No store, order or customer data is sent. WordPress.org privacy policy: https://wordpress.org/about/privacy/

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/hdwebmobile-order-bump` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress. WooCommerce must already be installed and active.
3. Go to **WooCommerce > HDWebmobile > Order Bump** to choose a product and discount.

== Frequently Asked Questions ==

= Does it work with High-Performance Order Storage (HPOS)? =
Yes. The plugin declares HPOS compatibility and uses the WooCommerce order API, so it works with both HPOS and the older posts-based order storage.

= Does it work with the block-based Cart and Checkout? =
Yes. The offer shows on the block-based Cart and on the classic cart, and its price is recalculated with every cart update.

= Will it work with my theme? =
It extends WooCommerce's own cart and checkout, so it follows your theme's styling on both classic and block themes.

= Does it send data to external services? =
No store, order or customer data is sent anywhere, and there is no tracking. The only remote request is an optional WordPress.org plugin lookup that an administrator can turn on; see the External services section.

== How to Use ==

= 1. Configure the offer =
Pick a product, a discount percentage, and a headline.

= 2. Shoppers see it on the cart page =
A single "Add this deal" link adds the product at the discounted price -- computed server-side every time.

== Screenshots ==

1. The order-bump offer on the cart page.
2. The settings screen under WooCommerce > HDWebmobile.

== Changelog ==

= 1.0.0 =
* Initial release: a single cart-page order bump, priced entirely server-side from the product's real regular price.
