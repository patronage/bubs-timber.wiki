## Todo

* setting up apache
* local config files
* database imports

## Customizing plugins

Sometimes you want to enable plugins only in your local environment (like debug plugins).

Other times you want to disable plugins locally (like things that rely on services like memcache).

Inside of `wp-content/mu-plugins/`local-plugins.php` you can customize what gets enabled/disabled for you personally.

## ACF Fields

See the [ACF wiki page](ACF) for details on how we use version control to store our custom field settings.