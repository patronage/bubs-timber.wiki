## Production Plugins

These are plugins that we'll enable on the live site, adding functionality primarily for content editors.

We don't typically use slideshows, carousels, or other plugins which add user facing functionality. In capable hands, it's easier and more flexible to use ACF to customize the editor experience, and your own usage of Javascript and CSS to get the functionality you want.

* advanced-custom-fields-pro -- 
* bottom-admin-bar --
* disable-emojis --
* duplicate-post --
* enable-media-replace --
* google-apps-login --
* post-type-archive-links
* page-template-filter --
* post-type-switcher --
* term-management-tools --
* transients-manager --
* wordpress-seo --

## Development Plugins

These plugins typically aren't enabled in production. They are enabled via a file located in `mu-plugins/local-plugins.php` (This gets created via the first `composer install`).

`local-plugins.php` allows you to force plugins which might be enabled or disabled in plugin to have a different behavior when developing locally. This file doesn't get checked into GIT, so each developer can customize as they'd like.

Here is a full list of these plugins we include in Bubs:

* airplane-mode -- 
* debug-bar -- 
* debug-bar-timber -- 
* query-monitor --
* user-switching --

