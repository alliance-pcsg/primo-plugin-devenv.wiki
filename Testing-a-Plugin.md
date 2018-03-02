_this example assumes you're testing the plugin `coolBiz`, which was created in the [Getting Started](https://github.com/alliance-pcsg/primo-plugin-devenv/wiki/Getting-Started) example._

let's test the component `coolBizView`. code we add to `test/bootstrap.js` will be run as part of `custom.js` when the environment loads, so we can use it to embed our component in a hook:
```js
var app = angular.module('viewCustom', ['coolBiz'])

// embed the component in the prmIconAfter hook
app.component('prmIconAfter', {
  template: '<cool-biz-view />'
})
```
open a browser, and start up the dev environment so we can see our changes:
```sh
$ yarn start # or npm start, or gulp
```
now we should see "hello Cool Biz!!!!" popping up where icons are loaded. webpack will create the files `coolBiz.js` and `coolBiz.min.js` in the `dist/` directory, which are the bundled and minified versions of our new plugin.

try adding more code to `coolBizView` - the changes should cause webpack to rebuild the plugin and browsersync to refresh your view automatically.