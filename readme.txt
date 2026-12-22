=== Product Sort and Display for WooCommerce ===

Contributors: a3rev, nguyencongtuan
Tags: WooCommerce, WooCommerce Shop Page, WooCommerce Products, WooCommerce Product Display, WooCommerce Product sort.
Requires at least: 6.0
Tested up to: 7.2
Stable tag: 2.4.6
License: GPLv3
License URI: http://www.gnu.org/licenses/gpl-3.0.html

Create a true Supermarket shopping experience. Sort and show products on Shop page by category - auto show On Sale or Featured first, Endless Scroll.

== DESCRIPTION ==

Walk into any shop, Supermarket or Department store and what do you see - products organized and grouped in aisle and areas. 'Walk' into any WooCommerce store page and what does your customer / client see - an almost entirely random display of products sorted mostly by date of publishing.

That has always seemed crazy to us. What shop owner would just keep stacking new stock at the front of all the other stock in their shop in any order. None is the answer! So why is that exactly what all of our virtual WooCommerce stores do?

We decided to build a plugin that would fix that. With Product Sort and Display for WooCommerce installed you can do the following:

* Sort products to show by category on shop page.
* Sort category order on shop page by drag and drop.
* Set the number of products to show per category on the shop page with link to view all.
* If Parent Category has no products attached to it - will show products from the Parents Child Categories.
* Option to switch Product Categories ON | OFF for display on shop page.
* Set to auto show all current 'On Sale' products first in each category on the shop page.
* Set to auto show all 'featured' products in each category on the shop page.
* Activate Endless scroll feature for your shop page.
* Select Auto Endless Scroll or Scroll on Click.
* Set how many category group of products show before pagination or endless scroll loads.
* Intelligent Navigation shows customers the total number of products in the category they are viewing with a link to view all.
* Endless Scroll feature (option) for seamless customer scrolling through the entire shop page makes for quick and very easy shop browsing.

= 2 NEW PRODUCT SORT FEATURES =

* Auto show any 'On Sale' products first in the Category View on shop page.
* Auto show any 'featured' products first in the category view.

= INTELLIGENT BROWSING =

* Show the current number of products being viewed and total products in Category.
* 'No more product to view' message when all products are showing.

= VISUAL SEPARATOR =

* Add a visual separator between each Product Category group of products.
* Style the separator with in plugin style options - no coding
* Set padding in px above and below the separator.

= PREMIUM VERSION =

The Premium version of this plugin is for those who want Sort and Display applied to their stores Product Category and Product Tag pages. It has ALL the features of this Free version - Apply Sort and Display to the shop page - plus these advanced features:

* Apply Sort and display to the entire store - Product Category and Product Tags pages
* Show Sub Categories with products on their Parent Category page.
* Set the number of products to show in parent and each child category
* Set Parent Cat to show no products - just show Child cats and products.
* If parent Category has no products because all products are in the child categories set to show child cats with products
* Custom Sort Featured and On Sale is added to WooCommerce Sort features for Category and Tags pages
* Endless Scroll feature for Product Category and Product tag pages
* Apply all settings globally from the admin dashboard with individual setting on each category e.g. Sort type, number of products to show

View details here on the [a3rev.com](http://a3rev.com/shop/woocommerce-product-sort-and-display/) site

= CONTRIBUTE =

When you download Product Sort and Display for WooCommerce, you join our the a3rev Software community. Regardless of if you are a WordPress beginner or experienced developer if you are interested in contributing to the future development of Product Sort and Display or any of our other plugins on Github head over to the Product Sort and Display[GitHub Repository](https://github.com/a3rev/woocommerce-product-sort-and-display) to find out how you can contribute.

Want to add a new language? You can contribute via [translate.wordpress.org](https://translate.wordpress.org/projects/wp-plugins/woocommerce-product-sort-and-display)

== Installation ==

= Minimum Requirements =

* PHP version 7.4 or greater is recommended
* MySQL version 5.6 or greater is recommended

= Automatic installation =

Automatic installation is the easiest option as WordPress handles the file transfers itself and you don't even need to leave your web browser. To do an automatic install of Product Sort and Display, log in to your WordPress admin panel, navigate to the Plugins menu and click Add New. Search Product Sort and Display for WooCommerce. Click install.

= Manual installation =

The manual installation method involves downloading our plugin and uploading it to your web server via your favourite FTP application.

1. Download the plugin zip file from WordPress to your computer and unzip it
2. Using an FTP program, or your hosting control panel, upload the unzipped plugin folder to your WordPress installations wp-content/plugins/ directory.
3. Activate the plugin from the Plugins menu within the WordPress admin.


== Screenshots ==

1. Show products by category on the WooCommerce Shop page.
2. Use new Sort types to show your most important products where they should be - first up
3. If your theme does not support endless scroll - activate the plugins Endless Scroll feature.


== Usage ==

1. Install and activate the plugin

2. On WordPress Amin page go to WooCommerce menu > Sort & Display menu

3. Settings Tab - Turn Endless Scroll on for your shop page.

4. Endless Scroll - active on Shop Page.

5. Go to Products menu > Categories menu - drop and drag product categories in the order you want them to display on the shop page.

6. Visual ON | OFF switch on each category. Switch OFF any product category that you do not want to show on the shop page 

7. Enjoy endlessly tweaking your store page product layout.


== Frequently Asked Questions ==

= When can I use this plugin? =

On any WordPress install that has the WooCommerce plugin installed and activated.


== Changelog ==

= 2.4.6 - 2026/12/22 =
* This maintenance release has security hardening plus compatibility with WordPress 7.2 and WooCommerce 11.4 - please run this update now.
* Security - Tightened input and permission checks on the settings and shop pages
* Tweak - Cached queries are now cleared automatically when the status, visibility, price or stock of a product changes
* Tweak - Pages opened with extra address parameters no longer use the cached queries
* Tweak - Tested for compatibility with WordPress 7.2
* Tweak - Tested for compatibility with WooCommerce 11.4

= 2.4.5 - 2026/07/02 =
* This maintenance release has a security patch - please run this update now.
* Security - Hardened internal admin AJAX handlers with stricter permission checks
* Security - Improved data sanitization and output escaping across admin screens
* Framework - General code hygiene and consistency improvements

= 2.4.4 - 2026/03/31 =
* This maintenance release has bug fixes and compatibility with WordPress 7.0, WooCommerce 10.6
* Tweak - Tested for compatibility with WordPress 7.0
* Tweak - Tested for compatibility with WooCommerce 10.6
* Tweak - Improved plugin initialization sequence for better reliability
* Fix - Resolved PHP warnings on image size registration when settings are not yet saved
* Fix - Resolved admin interface loading issue on taxonomy edit pages
* Framework - Updated LESS compiler for compatibility with PHP 8.2 onwards

= 2.4.3 - 2024/07/13 =
* This release has various tweaks for compatibility with WordPress 6.6 and WooCommerce 8.9.3.
* Tweak - Tested for compatibility with WordPress 6.6
* Tweak - Tested for compatibility with WooCommerce 8.9.3

= 2.4.2 - 2024/03/21 =
* This maintenance release has a security patch - please run this update now.
* Security - add nonce check for admin-ajax.php

= Earlier versions =

The full changelog, back to 1.0.0, is in [changelog.txt](https://plugins.svn.wordpress.org/woocommerce-product-sort-and-display/trunk/changelog.txt).

== Upgrade Notice ==

= 2.4.4 =
This maintenance release has bug fixes and compatibility with WordPress 7.0, WooCommerce 10.6

= 2.4.3 =
This release has various tweaks for compatibility with WordPress 6.6 and WooCommerce 8.9.3

= 2.4.2 =
This maintenance release has a security patch - please run this update now.

= 2.4.1 =
This maintenance release has plugin framework updates for compatibility with PHP 8.1 onwards, plus compatibility with WordPress 6.4.1 and WooCommerce 8.2

= 2.4.0 =
This release has compatibility with WordPress 6.2.0, WooCommerce 7.6.0 plus declared compatibility with WooCommerce HPOS.

= 2.3.0 =
This feature release removes the fontawesome lib and replaces icons with SVGs plus adds Default Topography option to font controls and has compatibility with WooCommerce 7.2

= 2.2.4 =
This maintenance release has 1 bug fix and compatibility with WooCommerce 7.1

= 2.2.3 =
This maintenance release has a security vulnerability patch, plus compatibility with WordPress major version 6.1.0 and WooCommerce version 7.0

= 2.2.2 =
This maintenance release has a Undefined variable bug fix plus compatibility with WooCommerce 6.8.2

= 2.2.1 =
This release fixes a bug with the just released version 2.2.0

= 2.2.0 =
This release is for compatibility with WordPress major version 6.0 and WooCommerce version 6.5.1. It and includes various code tweaks and tweaks to harden security.

= 2.1.0 =
This release has a new Google Fonts API Validation feature plus compatibility with WordPress 5.9 and WooCommerce 6.1.1

= 2.0.15 =
This maintenance release has check for compatibility with PHP version 8.x and WooCommerce 5.9

= 2.0.14 =
This maintenance release fixes an issue with Product Sort by most recent not working.

= 2.0.13 =
This maintenance release has code tweaks for compatibility with WordPress Major version 5.8, WooCommerce version 5.5.1 and some Security Hardening.

= 2.0.12 =
This maintenance release updates 23 deprecated jQuery functions for compatibility with the latest version of jQuery in WordPress 5.7

= 2.0.11 =
This maintenance release is for compatibility with WordPress 5.7 and WooCommerce 5.1

= 2.0.9 =
This maintenance release is for compatibility with WooCommerce major version 4.9.0

= 2.0.8 =
This is an important maintenance release that updates our scripts for compatibility with the latest version of jQuery released in WordPress 5.6

= 2.0.7 =
This maintenance release has fixes for compatibility issues with the latest version of jQuery in WordPress 5.6

= 2.0.6 =
* This maintenance release is for compatibility with WooCommerce 4.8.0

= 2.0.5 =
This maintenance release has tweaks and a fix for compatibility with WordPress major version 5.6, WooCommerce 4.7.1 and PHP 7.4.8

= 2.0.4 =
* This maintenance release adds a fix for a conflict with customers who are using the jQuery Helper plugin and compatibility with latest version of WooCommerce 4.4.1

= 2.0.3 =
This maintenance release is for compatibility with WordPress major version 5.5 and WooCommerce 4.3.1.

= 2.0.2 =
This maintenance release updates the shop page template caching function and compatibility with WooCommerce 4.1.0

= 2.0.1 =
This maintenance release is for compatibility with WordPress 5.4, WooCommerce 4.0.1, Travis CI build unit test for compliance with WordPress PHP coding standards and PHP tweaks for compatibility with PHP v 7.0 to 7.4

= 2.0.0 =
This is a major feature release. Please be sure to backup before you run this! Completes the full refactor of PHP to Composer, adds multiple new Product Sort Capabilities to shop page, full rework of the Sort and Display features on Product Category admin plus compatibility with WooCommerce 3.9.1 and WordPress 5.3.2

= 1.9.0 =
This feature release has a lot including compatibility with WooCommerce 3.8.0, WordPress 5.3.0, PHP upgrade to Composer PHP Dependency Manger and a full security review and update.

= 1.8.8 =
This is a maintenance upgrade to fix a potentially fatal error conflict with sites running PHP 7.3 plus compatibility with WordPress v 5.2.2 and WooCommerce 3.6.4

= 1.8.7 =
Maintenance update. Please run this now to resolve a PHP Fatal Error when updating products.

= 1.8.6 =
This maintenance update is tweaks for compatibility with WordPress 5.2.0 and WooCommerce 3.6.0 major new versions whilst maintaining backward compatibility.

= 1.8.5 =
This maintenance update is for compatibility with WordPress 5.0.2, WooCommerce 3.5.3 and PHP 7.3. It also includes performance updates to the plugin framework.

= 1.8.4 =
Maintenance Update. Compatibility with WooCommerce 3.4.0, WordPress 4.9.6 and the new GDPR compliance requirements for users in the EU

= 1.8.3 =
Maintenance Update. This version updates the Plugin Framework to v 2.0.2, adds full compatibility with a3rev Dashboard, WordPress v 4.9.4 and WooCoomerce v 3.3.1

= 1.8.2 =
Maintenance Upgrade. Tweaks for compatibility with WooCommerce 3.2.0 and WordPress 4.8.2

= 1.8.1 =
Maintenance Update. 1 bug fix plus compatibility with WooCommerce version 3.1.1 and WordPress version 4.8.1

= 1.8.0 =
Feature Update. 2 code tweaks for compatibility with WordPress major version 4.8.0 and WooCommerce version 3.0.7 plus launch of public Github repo for source code

= 1.7.6 =
Maintenance Update. 7 code updates for compatibility with WooCommerce Version 3.0.4 backward to 2.6.0 and WordPress 4.7.4

= 1.7.5 =
Maintenance Update. 3 code tweaks for compatibility with WordPress v 4.7.4, WooCommerce v 2.6.14 and PHP 7.0 global variable

= 1.7.4 =
Maintenance Update. 1 sort order tweak plus full compatibility with WooCommerce version 2.6.8

= 1.7.3 =
Maintenance Update. 3 code tweaks for compatibility with Responsi Framework

= 1.7.2 =
Maintenance Update. 1 blog card display on mobile bug fix

= 1.7.1 =
Maintenance Update. 4 code tweaks and 1 bug fix for full compatibility with WooCommerce 2.6.7 and WordPress 4.6.1

= 1.7.0 =
Feature Upgrade. Added the option to turn Product Categories ON | OFF on shop page plus full compatibility with WordPress 4.6.0 and WooCommerce 2.6.4

= 1.6.0 =
Feature Upgrade. Added option to set line height to the dynamic font editor

= 1.5.5 =
Maintenance Update. Tweak and tested for full compatibility with WooCommerce version 2.6.3 and WordPress version 4.5.3

= 1.5.4 =
Maintenance Update. Update now for full compatibility with WooCommerce version 2.6.1 amd WordPress version 4.5.2

= 1.5.3 =
Maintenance Update. 2 code tweaks and 1 bug fix to resolve conflict with WooCommerce Price Filter Widget

= 1.5.2 =
Maintenance Update. 2 tweaks for full compatibility with upcoming major WordPress version 4.5.0

= 1.5.1 =
Maintenance Update. 1 Bug fix 3 code tweaks for full compatibility with WooCommerce v 2.5.4 and WordPress v 4.4.2

= 1.5.0 =
Major Upgrade for full compatibility with WooCommerce v2.5 with backward compatibility to v2.1 - 3 new features, 5 major code Tweaks and 2 bug fixes

= 1.4.1 =
Maintenance Update. 6 code tweaks for full compatibility with WordPress major version 4.4 and WooCommerce version 2.4.12

= 1.4.0 =
Feature Upgrade. 3 new features including support for all WC sort options for Shop page plus for new WC default sort plus 1 bug fix. Also full compatibility with WordPress version 4.3.1

= 1.3.5 =
Major Maintenance Upgrade. 6 Code Tweaks plus 3 bug fixes for full compatibility with WordPress v 4.3.0 and WooCommerce v 2.4.4

= 1.3.4 =
Maintenance Upgrade. One custom sort Featured and On Sale bug fix plus Removed all Pro Version setting boxes from admin panels. Tweak for full compatibility with WooCommerce Version 2.3.13 and WP 4.2.3

= 1.3.3 =
Maintenance Upgrade. 1 tweak for full compatibility with plugins or themes have use masonry scripts

= 1.3.2 =
Maintenance Upgrade. 2 tweaks for full compatibility with plugins that have pre-set product views based on roles. Example product price

= 1.3.1 =
Maintenance Upgrade. 2 x code tweaks to fix bug on shop page display that was in yesterday version 1.3.0 feature release

= 1.3.0 =
Feature Upgrade. Major performance upgrade with optimized database queries and in-plugin caching

= 1.2.1 =
Maintenance Upgrade. 2 code Tweaks for new a3 Plugin Framework released in version 1.2.0

= 1.2.0 =
Major Feature Upgrade. Massive admin panel UI and UX upgrade. Includes 8 new features, 1 bug fix plus full compatibility with WooCommerce Version 2.3.11

= 1.1.8 =
Important Maintenance Upgrade. 2 x major a3rev Plugin Framework Security Hardening Tweaks plus full compatibility with WooCommerce 2.3.10

= 1.1.7 =
Maintenance Upgrade. 2 bugs fix and 2 security Tweaks, full compatibility with WordPress 4.2.2 and WooCommerce 2.3.9

= 1.1.6 =
Important Security Patch! - please run this update now. Fixes XSS vulnerability declared and patched in WordPress Security update v 4.1.2

= 1.1.5 =
Maintenance upgrade. Code tweaks for full compatibility with WordPress 4.2.0 and WooCommerce 2.3.8

= 1.1.4 =
Upgrade now for full compatibility with WooCommerce Version 2.3.7 and WordPress version 4.1.1

= 1.1.3 =
Upgrade now for full compatibility with WooCommerce major version release 2.3.0 with backward compatibility to WooCommerce v 2.2.0

= 1.1.2 =
Upgrade now for Infinite Scroll bug fix, plus support for a3 Lazy Load and full compatibility with WooCommerce 2.2.10 and WordPress 4.1

= 1.1.1 =
Upgrade now for full 1 Sass bug fix and full compatibility with WooCommerce Version 2.2.2 and WordPress 4.0

= 1.1.0 =
Major version upgrade. Full front end and back end conversion to Sass and Tweaks for full compatibility with soon to be released WooCommerce 2.2

= 1.0.5.3 =
Minor version upgrade to keep the Lite Version in synch with Pro version upgrade.

= 1.0.5.2 =
Minor version upgrade. Improved Product Cat create and edit pages UI for lite version users.

= 1.0.5.1 =
Update your plugin now for tweaks for full compatibility with WooCommerce Version 2.1.12

= 1.0.5 =
Upgrade now for 2 New Features, 2 framework code tweaks, 1 bug fix and full compatibility with WooCommerce version 2.1.11

= 1.0.4.3 =
Minor version update - missed 2 tweaks from yesterdays version 1.0.4.2 release.

= 1.0.4.2 =
Update now for 5 Framework code tweaks and full compatibility with WooCommerce version 2.1.9 and WordPress version 3.9.1

= 1.0.4.1 =
Important Upgrade! Upgrade now for full compatibility with WordPress version 3.9 and backwards to WP v3.7

= 1.0.4 =
Upgrade now for full compatibility with WooCommerce Version 2.1 and WordPress version 3.8.1. Includes full backward compatibly with WooCommerce versions 2.0 to 2.0.20.

= 1.0.3 =
Upgrade now for full a3rev Plugin Framework compatibility with WordPress version 3.8.0 and backwards. New admin interface full mobile and tablet responsive display.

= 1.0.2 =
Upgrade your plugin now to the new a3rev plugin framework and intuitive app style admin interface plus 6 associated tweaks and 3 bug fixes and full compatibility with WP 3.7.1 and Woocommerce 2.0.20.

= 1.0.1 =
Upgrade now for a page load bug fix on sites the have SSL