### prerequisites
- [node.js](https://nodejs.org/en/) (latest LTS)
- a package manager ([yarn](yarnpkg.com) or [npm](https://www.npmjs.com/))

### setup
let's assume we are beginning work on a new primo-explore plugin called `cool-biz`.

download the repository to a directory named after our plugin:
```sh
$ git clone https://github.com/alliance-pcsg/primo-plugin-devenv.git cool-biz
$ cd cool-biz
```

edit the `webpack.config.js` file to reflect the name of our new plugin. we need to replace the default name `myPlugin`.
```js
module.exports = {
    entry: {
        'coolBiz': './src/index.js',
        'coolBiz.min': './src/index.js'
    },
    output: {
        filename: '[name].js', // leave this as-is
        libraryTarget: 'umd',
        library: 'coolBiz'
    },
    // ... leave the rest as-is
```

edit `src/index.js` and `test/bootstrap.js` as well, replacing `myPlugin` with our new name.

`src/index.js`:
```js
import angular from 'angular'

export default angular.module('coolBiz', [])
```
`test/bootstrap.js`:
```js
var app = angular.module('viewCustom', ['myPlugin'])
```

install our development dependencies:
```sh
$ yarn # or npm install
```

remove the .git directory and initialize as a fresh repository to track changes:
```sh
$ rm -rf .git/
$ git init
```

you're all set to start developing!
### next steps
have a look at [Adding a Component](https://github.com/alliance-pcsg/primo-plugin-devenv/wiki/Adding-a-Component) for instructions on adding some functionality to the plugin.