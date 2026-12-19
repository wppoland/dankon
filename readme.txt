=== Dankon - Tips and Gratuity for WooCommerce ===
Contributors: motylanogha
Tags: tips, tip, tipping, donations, gratuity
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.1
Requires Plugins: woocommerce
Stable tag: 1.1.14
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Let customers add an optional tip or donation at checkout: preset amounts, applied to the order total and updated live.

== Description ==

Dankon adds an optional tip or donation control to the WooCommerce checkout.
Customers pick a preset amount, either a flat figure or a percentage of their
order, and the tip is added to the order totals as a fee and saved on the order.

Choosing an amount recalculates the totals through WooCommerce's own checkout
AJAX, so the figure customers see before they pay always includes the tip.
Percentage presets are worked out from the current subtotal, so they stay
correct if the cart changes.

Everything lives on one screen under **WooCommerce > Dankon Tips**: the label and
description shoppers see, whether presets are fixed amounts or percentages, and
the preset values themselves.

The code is on GitHub at [github.com/wppoland/dankon](https://github.com/wppoland/dankon) if you want to read
it, report a bug or suggest a preset workflow we have missed.

= Documentation and links =

* **Documentation**: [plogins.com/dankon/docs/](https://plogins.com/dankon/docs/)
* **Plugin page**: [plogins.com/dankon/](https://plogins.com/dankon/)
* **Source code**: [github.com/wppoland/dankon](https://github.com/wppoland/dankon)
* **Bug reports and feature requests**: [github.com/wppoland/dankon/issues](https://github.com/wppoland/dankon/issues)
* **Dankon Pro**: [plogins.com/dankon-pro/](https://plogins.com/dankon-pro/)


= Features =

* Preset tip amounts: fixed currency values or a percentage of the cart.
* Applied as a native WooCommerce cart fee, so it shows in totals and on the order.
* Recalculates as soon as the customer picks an amount, via WooCommerce checkout AJAX.
* Editable label and description.
* Opt-in by default: "No tip" is preselected, and tips are added as a non-taxable fee.
* Renders nothing when tipping is disabled or no presets are set, so the checkout is never cluttered with an empty control.
* Buttons are keyboard operable, with a visible focus ring and reduced-motion handling.
* Ships with a POT file for translation and removes its option on uninstall.
* Declares HPOS compatibility. The control renders on the classic (shortcode) checkout.

Reporting a security issue: email security@wppoland.com, and under our [coordinated disclosure policy](https://plogins.com/security/) we acknowledge reports within 72 hours, assess within 5 working days, and aim to patch or withdraw a confirmed critical issue within 7 days. Security updates are provided for 5 years from the release of each major version.

== Dankon Pro ==

Dankon Pro is a separate paid plugin that extends Dankon.

Included in Dankon:

* Preset amounts
* No tip by default
* Native fee
* Live totals
* Accessible control

Dankon Pro adds:

* Round-up tip
* Tip goal progress bar
* Tip recipients
* Tip reports
* Post-purchase tipping

The free edition is not a trial and its features stay available without a time limit.

* **Dankon Pro** - [plogins.com/dankon-pro/](https://plogins.com/dankon-pro/)
* **Compare editions and pricing** - [plogins.com/dankon-pro/pricing/](https://plogins.com/dankon-pro/pricing/)
* **PRO documentation** - [plogins.com/dankon-pro/docs/](https://plogins.com/dankon-pro/docs/)

== Installation ==

1. Upload the plugin to `/wp-content/plugins/dankon`, or install via Plugins > Add New.
2. Activate it. WooCommerce must be installed and active.
3. Go to **WooCommerce > Dankon Tips**, enable tipping and set your presets.

== Frequently Asked Questions ==

= Does it require WooCommerce? =

Yes. WooCommerce must be installed and active.

= Are tips taxed? =

No. Tips and donations are added as a non-taxable fee.

= How does a percentage tip work? =

A percentage preset is calculated from the cart subtotal at the moment of
selection and recalculated whenever the cart changes, so it always reflects the
current order.

= Where is the tip stored? =

The tip is added to the order as a standard WooCommerce fee, so it appears in the
order totals, emails and reports. The amount is also saved as order meta for
auditing.

= Is tipping optional for customers? =

Yes. The default selection is "No tip", keeping it fully opt-in.


= Does this plugin work on WordPress Multisite? =

Yes. This plugin is compatible with WordPress Multisite. Network activate it or activate it on individual sites; each site keeps its own settings and data.

== Screenshots ==

1. The tip control on the checkout page.
2. The Dankon settings screen under WooCommerce.

== External Services ==

Dankon does not connect to, send data to or load resources from any external service. It runs entirely on your own site.

The customer's tip choice is posted to WordPress's own `admin-ajax.php` on the same origin, then WooCommerce recalculates the checkout totals; no third party is involved. Settings are kept in the `tipping_settings` option (with `tipping_db_version` tracking the schema), and each tip is recorded both as a native WooCommerce cart fee and as the `_tipping_amount` order meta. The plugin does not send any email of its own.

== Translations ==

Dankon is fully translatable and ships the `dankon.pot` template. Translations are delivered by WordPress.org language packs from translate.wordpress.org, which is where Polish, German and Spanish are being contributed; the package itself carries no compiled translation files.

== Privacy ==

Dankon stores its settings in your WordPress database, keeps a shopper's tip choice in the WooCommerce session until checkout and records the tip on the order, sets no cookies of its own and sends nothing off-site. Deleting the plugin removes its options and the PRO notice dismissal user meta. The tip itself is part of the order, so the tip fee line and the `_tipping_amount`, `_tipping_preset` and `_tipping_recipient` order meta stay on your orders.

Full details: [plogins.com/dankon/privacy/](https://plogins.com/dankon/privacy/)

== Changelog ==

= 1.1.14 =
* Fixed: the readme and privacy notes now say that the tip amount, preset and recipient stay on orders after the plugin is deleted.

= 1.1.13 =
* Fix: screen readers now hear the chosen tip and the new order total after a tip change; the status line sat inside the checkout block that WooCommerce replaces on refresh. PRO notice card renamed to "Tip goal progress bar" (one goal). Removed an unused field from the PRO notice config that still carried old release wording.

= 1.1.12 =
* PRO notice on the settings screen: cards corrected to what the PRO plugin does, and plainer wording.

= 1.1.11 =
* The Dankon Pro notice describes round-up and recipients as they work: round-up is a store setting that raises a tip the shopper picked (No tip stays zero), and each tip goes to one recipient the shopper chooses. It no longer mentions one-tap rounding or splitting a tip across recipients.

= 1.1.10 =
* Plugins list shows a shortcut to the settings screen.

= 1.1.9 =
* Changed: dark styling follows the theme's color scheme instead of the visitor's operating system, so widgets stay light on light themes; older browsers keep the previous behaviour.

= 1.1.8 =
* Changed: internal template variable renamed with the plugin prefix (no visible change).

= 1.1.7 =
* Fixed: deleting the plugin on a multisite network now removes its settings from every site, not only the main one.

= 1.1.6 =
* Fixed: orders placed through the block checkout now record the tip amount, preset and recipient on the order, as classic checkout orders already did.

= 1.1.5 =
* The Krompago line under Ecosystem integrations links to the plugin search on the Add Plugins screen when Krompago is not installed.

= 1.1.4 =
* Settings: added an Ecosystem integrations card that says whether Krompago - Checkout Fees for WooCommerce is active.

= 1.1.3 =
* Links point at the new plogins.com address and the renamed GitHub repository.

= 1.1.2 =
* The upgrade notice's "Coming soon" and "Get notified" labels are English source strings for every language; Polish sites used to get their own Polish source text, which translators in other languages then saw untranslated.

= 1.1.1 =
* The sidebar upgrade promo now follows the same dismissal as the banner. Dismissing the banner used to leave a full-height advert on the settings screen for good, which is not what the WordPress.org guideline on upgrade prompts means by used with moderation.

= 1.1.0 =
* Renamed to Dankon. The WordPress.org review team asks a plugin name to lead with a distinctive, coined identifier rather than a generic descriptive word. Dankon is Esperanto for thank you. The text domain follows the name; the stored data, the settings and every hook are unchanged.

= 1.0.13 =
* Fixed: the PRO upgrade promo kept selling to people who had already bought the paid edition. Only the banner could be dismissed, so the sidebar promo and the locked feature cards followed a paying customer around for good. The promo now checks whether the paid edition is active and steps aside when it is.
* Fixed: arrow glyphs in the admin menu paths, and in the strings handed to translators. An arrow inside a translatable string makes the glyph every translator's problem and changes the layout in any locale that drops it.

= 1.0.12 =
* Fixed: deleting the plugin left the per-user "dismiss" flag from the PRO notice in the database. Uninstall now removes it for every user, not just the one who dismissed it.

= 1.0.11 =
* The translation template was regenerated. 2 strings added to the plugin since the template was last built were missing from it, so no translator could reach them in any language. Nothing you see changes; what a translator can see does.

= 1.0.10 =
* Fixed the tip label and the supporting description staying English on a shop that is not in English. Both were plain strings in a config file rather than translatable ones, so they never reached the translation template and no language pack could replace them. On a Polish, German or Spanish checkout the shopper saw "Add a tip" and the English sentence under it, and the same English label was used for the tip line in the order totals and in order emails.
* Both texts are translatable now and follow the site language as soon as a translation for them exists. Translations arrive as WordPress.org language packs rather than in this download, so on a site with no pack for this plugin they stay English until one is published. If you typed your own wording (including your own translation), it is kept exactly as you saved it and nothing changes for you.
* The Label and Description fields in the Tipping settings now show the translated default as a placeholder. Leaving a field empty means "use the default in the site language" instead of freezing one language into the database.

= 1.0.9 =
* Renamed to Plogins Tipping - Tips and Gratuity for WooCommerce so the name leads with the brand rather than a generic word, which is what the WordPress.org plugin review team asks for. The plugin slug is unchanged.

= 1.0.8 =
* Tested against WordPress 7.1. Verified by activating this build on a clean 7.1 install with WooCommerce 11.1, not by editing the header.

= 1.0.7 =
* Fixed the PRO promo on the settings screen quoting a price in PLN. PRO is priced and charged in EUR, so an admin on a Polish site was shown a zloty amount and then billed in euro, and the zloty figure was a fixed conversion that drifted from the real charge as the rate moved. The promo now shows the euro price that is actually taken.

= 1.0.6 =
* Decimal percentage presets now show correctly on the checkout: a 2.5 preset is offered as "2.5%" instead of being rounded up to "3%" on the button while 2.5% was charged.
* The preset values help text now says decimals are allowed.

= 1.0.4 =
* Translations: completed Polish, German and Spanish for the PRO upgrade panel.

= 1.0.3 =
* Fixed low-contrast admin headings under an OS dark-mode preference.

= 1.0.2 =
* Added bundled Polish, German and Spanish translations for the plugin interface.

= 1.0.1 =
* First stable release.

= 0.1.3 =
* Renamed to Plogins Tipping for WooCommerce for a more distinctive plugin name.

= 0.1.2 =
* `TipSelection::resolveAmountForChoice()` and optional `$base` argument on `tipping/fee_amount` for order-based tip resolution.

= 0.1.1 =
* `tipping/recipients` filter for PRO recipient lists (empty by default).
* Optional `recipient` id in session and AJAX; persisted as `_tipping_recipient` on tipped orders.
* `tipping/control_before_options` action for PRO UI before preset buttons.
* Preset index saved as `_tipping_preset` order meta for reporting.

= 0.1.0 =
* Initial release: preset tips/donations on the checkout, applied as a WooCommerce cart fee with live totals, plus a WooCommerce settings screen.
