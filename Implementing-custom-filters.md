This documentation explains how to implement custom filters view, using the provided jquery.kingtable-lodash.js plugin.

## Example included in the source code
The file *custom-filters.html*, included in the source code, contains a working example of custom filters view. Please notice that:
* it implements _only_ the client side code; (filtering of results array is not implemented)
* the objective of this example is actually to only show how the front end can be implemented using the plugin 
As explained in other parts of the documentation; in order to see the example, is necessary to use a web server. Since the web server needs to implement certain methods, which are called by the client code using AJAX; it is recommended to use the provided [Flask](http://flask.pocoo.org/) development server.

## Code example
This example shows how to implement a custom filters page:
First, it is necessary to define an html template that will be used by the Lodash.template function; for example:
```html
  <script id="custom-filters" type="text/html">
    <div>
      <dl>
        <dt>
          <label for="red-from">Red range</label>
        </dt>
        <dd>
          <input id="red-from" type="text" name="red-from" />
          <input type="text" name="red-to" />
        </dd>
        <dt>
          <label for="green-from">Green range</label>
        </dt>
        <dd>
          <input id="green-from" type="text" name="green-from" />
          <input type="text" name="green-to" />
        </dd>
        <dt>
          <label for="blue-from">Blue range</label>
        </dt>
        <dd>
          <input id="blue-from" type="text" name="blue-from" />
          <input type="text" name="blue-to" />
        </dd>
      </dl>
    </div>
  </script>
```

Then, it is necessary to use it:
```js
      //add reference to window, just for debugging purpose
      $("#content").kingtable({
        id: "colors-table",
        url: "/api/colors",
        filtersView: "custom-filters"// <--- this tells the KingTable to build a filters view
        //... other options
      });
    })();
```