In order to use the jQuery-KingTable plugin, there are two options:
* download the source code, and work with the R.js modules, like in the provided index.html page
* download only the bundled source code (/dist/jquery.kingtable.js); or the minified source (/dist/jquery.kingtable.min.js)
It is also necessary to download the Open Iconic fonts and the .css code: once again it is possible to use the .less source code; or download only the compiled .css.

When using the **.css** files inside the repository [**dist** folder](https://github.com/RobertoPrevato/jQuery-KingTable/tree/master/dist/styles), the file **kingtable.css** contains all themes; but it is recommended to optimize your solution, by using the file: **kingtable.core.css**, which includes only the basic "flatwhite" theme; and eventually add the specific .css files of the desired themes.

## Dependencies
* [jQuery](https://jquery.com/), **or** [zepto](http://zeptojs.com/)
* [Lodash](https://lodash.com/)
* [R.js](https://github.com/RobertoPrevato/R.js)
* [OPEN iconic](https://useiconic.com/open/)
* A function to implement client side localization: like the provided _i.js_

## Zepto support
Despite being designed primarily as a jQuery plugin, the KingTable widget supports [zepto.js](http://zeptojs.com/).
In order to use it with zepto, the callbacks, deferred and selector plugins are required.
```html
  <script src="scripts/libs/zepto.js"></script>
  <script src="scripts/libs/zepto.callbacks.js"></script>
  <script src="scripts/libs/zepto.deferred.js"></script>
  <script src="scripts/libs/zepto.selector.js"></script>
```

### How to integrate with server side code
The KingTable logic defines an interface, in order to offer pagination and search out of the box.
When performing AJAX calls to fetch data that requires server side pagination (and therefore, server side sorting and searching),
it sends the following information:
```js
{
  fixed: [boolean],   // whether the table requires server side pagination or not
  page: [number],     // page number
  size: [number],     // results per page
  orderBy: [string],  // name of the property to use for sorting
  sortOrder: [string],// asc or desc
  search: [string],   // text search
  timestamp: [number] // the timestamp of the first time the table was rendered: useful for fast growing collections
}
```
When receiving an AJAX response, it expects the following structure, if results are paginated server side:
```js
{
  subset: [array],// array of items that respect the given filters
  total: [number] // the total count of items that respect the given filters: for example 13000
}
```
If, instead, a collection is meant to be small and to not grow over time and doesn't require server side pagination, then the server may return an array of items.
Please refer to the [working modes page](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Working-modes), for more information about the KingTable working modes.

For a working example of server side implementation using Python Flask web framework, and MongoDB, see the [Flask-Three-Template repository, spa-humbular branch](https://github.com/RobertoPrevato/flask-three-template/tree/spa-humbular).