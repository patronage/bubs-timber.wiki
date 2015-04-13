Inside the `_build` folder, we have a few scripts that we use to deploy sites.

Our typical setup is to have Travis CI handle deployment to production any time something touches master, but we also have a few manual scripts that can be run in case Travis is down, or when we want to do a one-off deploy to a staging site.

All dependencies are installed via Bower and Composer, and all built versions of code happens on travis, or in a one time deployment branch.  This is one area where we differ from other WordPress dev frameworks, we don't have our compiled files in Git.  We find this leans to cleaner code commits, and less merge conflicts.