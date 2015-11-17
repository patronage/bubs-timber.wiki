## Multi-site

If you want multi-site support, customize add the following lines to the `post-install-cmd` section of `composer.json`:

```
"cp -n _init/local.sql _data/local.sql 2>/dev/null || :",
"cp -n _init/gulpconfig.json gulpconfig.json 2>/dev/null || :",
```

### Editing `wp-config-local.php`

We have one WP site live at a time, when you flip between sites, you need to edit `wp-config-local.php` to comment out the other sites.  In this example, site2 is live.

```
// define( 'DOMAIN_CURRENT_SITE', 'site1.dev' );
// define( 'SITE_ID_CURRENT_SITE', 1 );
// define( 'BLOG_ID_CURRENT_SITE', 1 );

define( 'DOMAIN_CURRENT_SITE', 'site2.dev' );
define( 'SITE_ID_CURRENT_SITE', 2 );
define( 'BLOG_ID_CURRENT_SITE', 2 );
```

### Multiple themes

Some themes have a gulp configuration inside of each theme.  We prefer to have a single top level gulpfile, and use that to adjust the live theme to build/watch when developing, and to build all themes on release.

In dev, we only want to build and watch the theme we're working on.  To set the active theme, we adjust `gulpconfig.json`.

### Sharing between themes

If we have site themes that have some shared dependencies, but are still different enough to merit different themes, we'll create a `themes/_shared-assets` folder.  This isn't an actual theme, and it won't be selectable in the backend.

Within here, we can store shared SCSS, JS, shared twig partials, bower components, wordpress global theme helpers, and global ACF json files.

* for acf json, you need to [update the path it looks for](http://www.advancedcustomfields.com/resources/local-json/).
* scss can either be relative, or you can use the sass `includePaths` option.

### Apache

Sample config allowing for multiple domains:

```
<VirtualHost *:80>
    DocumentRoot "/Users/omar/sites/bubs"
    ServerName bubs.dev
    ServerAlias *.bubs.*
    ServerAlias *.site2.*
</VirtualHost>
```