## Multi-site

If you want multi-site support, customize add the following lines to the `post-install-cmd` section of `composer.json`:

```
"cp -n _init/local.sql _data/local.sql 2>/dev/null || :",
"cp -n _init/gulpconfig.json gulpconfig.json 2>/dev/null || :",
```

### Editing `wp-config-local.php`

TODO

### Multiple themes

Some themes have a gulp configuration inside of each theme.  We prefer to have a single top level gulpfile, and use that to adjust the live theme to build/watch when developing, and to build all themes on release.

In dev, we only want to build and watch the theme we're working on.  To set the active theme, we adjust `gulpconfig.json`.

### Apache

TODO