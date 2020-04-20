Inside the `_build` folder, we have a few scripts that we use to deploy sites

* `.deploy_exclude.txt` file allow us to remove files which are otherwise stored in git that we don't want deployed.
* `.deploy_include.txt` file allow us to add files which don't exist in git, but which are generated via the gulp build process that we do want deployed.
* `deploy.sh` actually does the deploying.
  * `composer install` will run `chmod +x ./_build/deploy.sh` to make this script executable
  * two variables, `STAGING_REMOTE` and `PRODUCTION_REMOTE` must be set to the proper git remotes.
  * to manually deploy to staging from your current branch, run `./_build/deploy.sh staging`
  * to manually deploy to production from your current branch, run `./_build/deploy.sh production`

Our typical setup is to have Github Actions handle deployment to production any time something touches master, but we also have a few manual scripts that can be run in case Github Actions is down, or when we want to do a one-off deploy to a staging site.

All dependencies are installed via Bower and Composer, and all built versions of code happen on Github Actions, or in a one time deployment branch. This is one area where we differ from other WordPress dev frameworks: we don't have our compiled files in Git. We find this leads to cleaner code commits and fewer merge conflicts.

There are some files in the repo which we don't need to push to production (e.g. readme.md, package.json, .scss files), for those our build script looks inside of `.deploy_exclude.txt` for files and folders to not deploy.

The inverse is also true, there are some files which are normally stored in `.gitignore`, like build files stored in  `dist` and `static` that we do want added and deployed.  These files are stored in `.deploy_include.txt`.

## Auto Deployment to WP Engine with Github Actions

We've included a Github Action (in the `.github/` folder) which can be used to deploy your site to WP Engine after deploying some changes to the `master` branch on Github. JS and SCSS assets are built using `gulp`, and everything deploys as it would if you ran `sh _build/deploy.sh`. The Github Actions deploy is optional and can be removed if you are not using WP Engine or do not want your site to automatically deploy.

In order to setup, a SSH key needs to be created and the private & public keys need to be set inside the Secrets section of your Github repo's settings. They should be called `WPENGINE_SSH_KEY_PUBLIC` and `WPENGINE_SSH_KEY_PRIVATE`. The same public key in `WPENGINE_SSH_KEY_PUBLIC` needs to be set inside inside the WP Engine environment in order to deploy.

You'll also want to setup a Slack webhook URL and set it as the `SLACK_WEBHOOK` environment variable. You will get deployment updates for both success and failure.

In our usage, we've found that a moderately complex site can deploy to WP Engine within 3-4 minutes of pushing code to Github.
