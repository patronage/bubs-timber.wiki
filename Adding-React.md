We build our own application as a single page app using React.

When doing WordPress sites, we still find it just as useful for dynamic data driven components, much cleaner than previous attempts to use jQuery spaghetti, backbone, handlebars, etc.

We use webpack to generate our components with hot reload support, then include a react-bundle.js file on a per template basis for the templates that have those components.

## Build process

We need to add webpack, and a whole bunch of associated transformers like Babel.  It's a lot, here is the one line NPM command:

`npm install --save-dev babel-core babel-eslint babel-loader eslint eslint-plugin-react jsx-loader react react-hot-loader webpack webpack-dev-server`

To the gulpfile, add this on top:

```
var webpack = require('webpack');
var WebpackDevServer = require('webpack-dev-server');
```

Then we'll create a `webpack` task that will read in a dev or production optimized config, and generate a `react-bundle.js`.  In dev, it will also spin up a webpack dev server instance, which will hot reload our updates.