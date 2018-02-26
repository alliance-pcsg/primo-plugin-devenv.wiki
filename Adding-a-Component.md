_this example assumes you're developing a component for the plugin `coolBiz`, which was created in the [Getting Started](https://github.com/alliance-pcsg/primo-plugin-devenv/wiki/Getting-Started) example._

## scaffolding the component

let's add a component to our new plugin. we'll call it coolBizView, and keep its code in a directory in `src/`:
```sh
$ cd src/
$ mkdir coolBizView
$ cd coolBizView
```
we'll create a javascript file for the component's code and an html file for its template:
```sh
$ touch index.js
$ touch template.html
```
let's add the following to `index.js`:
```js
import * as template from './template.html'

export default {
  template: template
}
```
and the following to `template.html`:
```html
<h1>hello Cool Biz!!!!</h1>
```
to add the component to our plugin, we need to `import` it in `src/index.js` and add it to the module declaration:
```js
import angular from 'angular'
import coolBizView from './coolBizView'

export default angular.module('myPlugin', [])
    .component('coolBizView', coolBizView)
```

now the component is available to be used in a `custom.js` that imports our plugin. to test it out, please see [Testing a Plugin](https://github.com/alliance-pcsg/primo-plugin-devenv/wiki/Testing-a-Plugin)

## adding functionality
coming soon...