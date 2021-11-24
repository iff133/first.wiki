## Create React App

* `yarn create react-app app`
* `cd app/`
* `yarn start`
* go to port 3000 - the app should be running

<https://create-react-app.dev/docs/getting-started/>

#### Add required packages

* `yarn add carbon-components@10.25.0 carbon-components-react@7.25.0 @carbon/icons-react@10.22.0 carbon-icons@7.0.7`
* `yarn add carbon-components@10.25.0 carbon-components-react@7.25.0 @carbon/icons-react@10.22.0 carbon-icons@7.0.7`
* `yarn add @carbon/type`
* `yarn add sass@1.29.0`
* `yarn add react-redux`
* `yarn add react-router-dom`
* `yarn add identity-obj-proxy`
* `yarn add @reduxjs/toolkit`
* `yarn add @testing-library/react`
* run `yarn install`

### Setting up jest to test react

<https://jestjs.io/docs/getting-started>

* `yarn add --dev jest`
* Generate a basic configuration file: `jest --init`
* Running from command line: `yarn jest --notify --config ./jest.config.js`
* Additional Configuration:
  * **Using Babel**:
    * `yarn add --dev babel-jest @babel/core @babel/preset-env`
    * <span dir="">Configure Babel to target your current version of Node by creating a </span>`babel.config.js`<span dir=""> file in the root of your project:</span>

      <div>

      `module.exports = {`

      </div>
      <div>

      `    presets: [`

      </div>
      <div>

      `        ["@babel/preset-env", { targets: { node: "current" } }],`

      </div>
      <div>

      `        "@babel/preset-react",`

      </div>
      <div>

      `    ],`

      </div>
      <div>

      `};`

      </div>

## Update NODE JS

When installing some of the yarn dependencies an error kept showing up: `node engine requires v>=12 but got v>=10.0.8` which **prevented installations of these packages**. In order to fix this the node js engine had to be updated.

I followed **Option 2** here: <https://phoenixnap.com/kb/update-node-js-version>

1. <span dir="">First, clear the npm cache:</span>
   * `sudo npm cache clean -f`
2. <span dir="">Install n, Node’s version manager:</span>
   * `sudo npm install -g n`
3. <span dir="">Install the latest stable version</span>:
   * `sudo n stable`
4. Run:
   * `PATH="$PATH"`