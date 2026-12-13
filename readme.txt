=== Extra Price Fields for WooCommerce – Display Extra Price Info on WooCommerce Products ===
Contributors: aman086, webholics
Donate link: https://www.paypal.me/webholics
Tags: woocommerce price, price suffix, price prefix, unit price, price label
Requires at least: 3.0.5
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Add custom text before or after any WooCommerce product price, like "per kg", "+ VAT", "per month" or "starting from". No code needed.

== Description ==

**Extra Price Fields for WooCommerce** is a lightweight plugin that lets you add a short custom text label next to the price of any WooCommerce product. You can show it **before** the price (a price prefix) or **after** the price (a price suffix). You set it per product, from the product edit screen, and you don't need to write any code.

Use it when the price alone doesn't tell the whole story:

* **Unit pricing:** `$250 per 100g`, `$4.99 / kg`, `$12 per sq ft`
* **Tax notes:** `$99 + VAT`, `$99 incl. GST`, `excl. tax`
* **Subscriptions and rentals:** `$29 per month`, `$150 per day`, `$45 / hour`
* **Starting prices:** `From $199`, `Starting at $49`
* **Quantity and packs:** `$10 per pack of 6`, `$3 each`
* **Shipping or extra-fee notes:** `+ delivery`, `Free shipping`, `Deposit only`
* **Legal or regional price notes** that some countries or industries require

= What the plugin does =

* Adds a **Price Extra Info** text field to every WooCommerce product, under **Product data → Advanced**.
* Adds a **Display extra info before price** checkbox, so you can pick whether the text appears as a prefix or a suffix.
* Shows the text wherever WooCommerce shows the product price: single product pages, shop and category pages, related products, and most themes and widgets that use the standard WooCommerce price output.
* Works with **simple products** and **variable products**. On variable products, the text appears next to the price range.
* Also shows the extra info in the **admin Products list**, so you can check your labels at a glance.
* Wraps the text in a `pro_price_extra_info` CSS class (shown at 80% font size by default), so you can style it from your theme.
* Lightweight: no settings page, no extra database tables, no front-end scripts. It uses the standard `woocommerce_get_price_html` filter.

= Why use this instead of custom code? =

You can add a price suffix with a PHP snippet, but a snippet usually puts the same text on every product. This plugin lets you set **different text for each product**, choose before or after per product, and change it at any time from the product editor. You don't need to edit `functions.php` or use a child theme.

= Pro version =

[Extra Price Fields for WooCommerce Pro](https://webholics.org/downloads/woocommerce-extra-price-fields-pro/) adds:

* Separate extra price info for **each variation** of a variable product
* **Shortcode** support inside the price info text
* Extra price info in the **Cart**
* Extra price info on the **Checkout** page
* Extra price info in **order emails** (coming soon)

= Other plugins by Webholics =

* [Views for WPForms](https://wordpress.org/plugins/views-for-wpforms-lite/): display WPForms entries on the front end
* [Views for Ninja Forms](https://wordpress.org/plugins/views-for-ninja-forms/): display Ninja Forms submissions on the front end
* [Views for Contact Form 7](https://wordpress.org/plugins/cf7-views/): display Contact Form 7 submissions on the front end

== Installation ==

= From your WordPress dashboard =

1. Go to **Plugins → Add New**.
2. Search for **Extra Price Fields for WooCommerce**.
3. Click **Install Now**, then **Activate**.

= Manual installation =

1. Download and unzip the plugin.
2. Upload the `woocommerce-extra-price-fields` folder to `/wp-content/plugins/`.
3. Activate the plugin from the **Plugins** menu in WordPress.

= Setup =

1. Go to **Products** and edit a product, or create a new one.
2. In the **Product data** box, open the **Advanced** tab.
3. Type your text in the **Price Extra Info** field, for example `per kg` or `+ VAT`.
4. Optional: tick **Display extra info before price** to show the text before the price instead of after it.
5. Click **Update**. The text now appears next to the price on your store.

WooCommerce must be installed and active.

== Frequently Asked Questions ==

= How do I add text after the price in WooCommerce? =

Install and activate Extra Price Fields for WooCommerce. Edit the product, go to **Product data → Advanced**, type your text in **Price Extra Info** (for example `per month`), and update the product. The text appears right after the price.

= How do I add text before the price in WooCommerce? =

Follow the same steps, then tick **Display extra info before price**. This works well for labels like `From`, `Starting at` or `Only`.

= Can I show a different label on each product? =

Yes. You set the extra price info per product, so each product can have its own text, or none at all.

= Can I show unit prices like "per kg" or "per 100g"? =

Yes. This is one of the most common uses. Enter `per kg`, `/ 100g` or any unit in the Price Extra Info field.

= Can I add "+ VAT", "incl. tax" or "excl. GST" next to prices? =

Yes. Type the tax note in the Price Extra Info field. The plugin only displays the text. It does not change how WooCommerce calculates tax.

= Does it change the actual product price? =

No. The plugin only adds display text next to the price. Your prices, taxes, cart totals and orders are not changed.

= Does it work with variable products? =

Yes. The free version shows one label next to the variable product's price range. To set a different label for each variation, use the [Pro version](https://webholics.org/downloads/woocommerce-extra-price-fields-pro/).

= Does it show the extra info in the cart, checkout or emails? =

The free version shows it wherever the product price is displayed, such as product, shop and category pages. Cart and checkout display are in the [Pro version](https://webholics.org/downloads/woocommerce-extra-price-fields-pro/), and order email support is coming soon.

= Can I style the extra price text? =

Yes. The text is wrapped in an element with the CSS class `pro_price_extra_info`. For example:

`.pro_price_extra_info { color: #777; font-size: 0.8em; }`

= Will it work with my theme? =

It works with any theme that uses WooCommerce's standard price output (the `woocommerce_get_price_html` filter), which includes most WooCommerce themes and page builders.

= Where did the field go? I can't find it in the General tab. =

From version 1.5.1, the field is in **Product data → Advanced**.

= I have a feature request or found a bug. =

Please [contact us](https://webholics.org/contact/) or post in the plugin support forum. We read all feedback.

== Screenshots ==

1. Extra price info shown next to the product price on the front end.
2. The Price Extra Info field and the "before price" option in the product Advanced tab.

== Changelog ==

= 2.1 =
* Security: sanitize and escape the extra price info text.
* Fix: broken Pro version link on the product edit screen.
* Fix: PHP notice when the extra price info field is missing on save.
* Fix: plugin name typo.

= 2.0.1 =
* Compatibility: tested with WordPress 6.8.

= 2.0 =
* Added compatibility for WooCommerce 3.5+.

= 1.5.2 =
* Added help text.

= 1.5.1 =
* Moved extra price info settings to the Advanced tab.

= 1.5 =
* Added option to show text before the price.
* Removed deprecated code for getting the product ID.

= 1.4 =
* Fixed extra info not showing for variable product prices.

= 1.3 =
* Fixed PHP warnings.

= 1.2 =
* Added support for variable products.

= 1.1.1 =
* Changed the admin field from number to text.
* Updated backend screenshot.

= 1.1 =
* Extra price info now accepts any text.

= 1.0 =
* First stable release.

== Upgrade Notice ==

= 2.1 =
Security update: extra price info text is now sanitized and escaped. Recommended for all users.
