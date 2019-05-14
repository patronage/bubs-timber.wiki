## Todo
* local config files
* database imports

## Autoload the version of Node specified in `.nvmrc`

The version of Node.js we use for Gulp can very per-project. We use `.nvmrc` to keep track of which version of Node.js a specific repo (or bubs instance) is using. This shortcut can be installed once and then whenever you switch project folders, the project's version of Node.js will be automatically loaded via NVM.

1. Install NVM
2. Install a few versions of node that we use across projects. `nvm install 8`, `nvm install 10`, `nvm install 12`
3. Add the following to your `~/.bashrc` or your `.zshrc` (if you use zsh):

```
load-nvmrc() {
  local node_version="$(nvm version)"
  local nvmrc_path="$(nvm_find_nvmrc)"

  if [ -n "$nvmrc_path" ]; then
    local nvmrc_node_version=$(nvm version "$(cat "${nvmrc_path}")")

    if [ "$nvmrc_node_version" = "N/A" ]; then
      nvm install
    elif [ "$nvmrc_node_version" != "$node_version" ]; then
      nvm use
    fi
  elif [ "$node_version" != "$(nvm version default)" ]; then
    echo "Reverting to nvm default version"
    nvm use default
  fi
}
add-zsh-hook chpwd load-nvmrc
load-nvmrc
```

4. `source ~/.bashrc` or `source ~/.zshrc` to reload your shell config. Now when you're changing directories into another project with a different node version, the correct version should autoload.

## Setting Up Apache

If you don't already have an Apache server setup on your mac, we recommend starting with MAMP per the doc below:

https://codex.wordpress.org/Installing_WordPress_Locally_on_Your_Mac_With_MAMP

## Customizing plugins

Sometimes you want to enable plugins only in your local environment (like debug plugins).

Other times you want to disable plugins locally (like things that rely on services like memcache).

Inside of `wp-content/mu-plugins/`local-plugins.php` you can customize what gets enabled/disabled for you personally.

## ACF Fields

See the [ACF wiki page](ACF) for details on how we use version control to store our custom field settings.