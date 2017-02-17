This documentation explains how to implement custom filters view, using the provided jquery.kingtable-lodash.js plugin.

## Demo
A live demo with custom filters is [available here](https://robertoprevato.github.io/demos/jqkingtable/complex-filters.html). In this demo, since the table is fixed (i.e. doesn't require ajax calls and server side pagination), filtering is implemented on the client side; therefore it is also useful to demonstrate how filters can be implemented using the KingTable widget.

## Example included in the source code
The file *custom-filters.html*, included in the source code, contains a working example of custom filters view. Please notice that:
* it implements _only_ the client side code; (the actual server side filtering is not implemented)
* the objective of this example is only to show how the front end can be implemented using the plugin 
* it doesn't implement form validation (soon I will create an example integrated with my [jQuery-DataEntry](https://github.com/RobertoPrevato/jQuery-DataEntry) plugin)

As explained in other parts of the documentation; in order to see the example, is necessary to use a web server. Since the web server needs to implement certain methods, which are called by the client code using AJAX; it is recommended to use the provided [Flask](http://flask.pocoo.org/) development server.

![custom-filters.html](https://robertoprevato.github.io/demos/jqkingtable/images/custom-filters.png)
## Code example
This example shows how to implement a custom filters page.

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
  });
```

## What the widget is doing internally
When defining a custom filters view, by default, the KingTable widget is performing automatically many operations, that are useful in most scenarios:

* automatical binding between the view and the model: it reads automatically values from: input, select, textarea elements; supporting checkboxes and radios.
* automatical binding between the filters and the page query string: useful for usability, since the url  of the page describes the content which is displayed due to filters
* creation of the view and of an "Advanced Filters" button, to toggle the filters view
* if the template includes a button with class "btn-clear-filters"; it works automatically as a "clear filters" button
* custom filters are automatically sent to the server side, when fetching collections
* shots to the server side, to refresh the collection, happen automatically as the user types into the fields, changes the selected item of select elements; clicks on checkboxes or radios

**Nota Bene:**
To work this way, though, the KingTable expects the form elements to have a "name" defined. This is standard html, and a old-school standard. The filters information sent to the server side contains these names, associated with the values.

## How the custom filters view can be defined
The KingTable widget offers few methods to obtain the custom filters HTML. Given the "filtersView" option, it may represent:
* the id of an element that contains the html template (normally, a script type="text/html" element)
* the name of a property, inside $.KingTable.Templates object, whose value is html
* an actual HTML
* overriding the base function **getCustomFiltersView**

## Client side filtering
The KingTable provides methods that allow to implement rapidly client side filtering. Please notice that client side filtering makes sense only when server side pagination is **not** required, therefore only for relatively small collections (ref. [working modes](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Working-modes)).
[A demo is available here](https://robertoprevato.github.io/demos/jqkingtable/complex-filters.html).

This example shows how to implement filters for a fixed table, using JavaScript:
```js
$("#content").kingtable({
    id: "colors-table",
    data: [{...}, {...}, {...}, ...],
    filtersView: "custom-filters",//can be the id of an element;
    filters: {
      //NB: the keys of filters object must match the name property of input elements
      //that are defined in the filters view
      "red-to": function (filter, obj) {
        var val = parseInt(filter.value);
        if (isNaN(val)) return true;
          //invalid value
        return val >= parseInt(obj.red);
      },
      "red-from": function (filter, obj) {
        var val = parseInt(filter.value);
        if (isNaN(val)) return true;
          //invalid value
        return val <= parseInt(obj.red);
      },
      "blue-to": function (filter, obj) {
        var val = parseInt(filter.value);
        if (isNaN(val)) return true;
          //invalid value
        return val >= parseInt(obj.blue);
      },
      "blue-from": function (filter, obj) {
        var val = parseInt(filter.value);
        if (isNaN(val)) return true;
          //invalid value
        return val <= parseInt(obj.blue);
      },
      "green-to": function (filter, obj) {
        var val = parseInt(filter.value);
        if (isNaN(val)) return true;
          //invalid value
        return val >= parseInt(obj.green);
      },
      "green-from": function (filter, obj) {
        var val = parseInt(filter.value);
        if (isNaN(val)) return true;
          //invalid value
        return val <= parseInt(obj.green);
      },
      "dominance": function (filter, obj) {
        var val = filter.value,
          red = parseInt(obj.red),
          green = parseInt(obj.green),
          blue = parseInt(obj.blue),
          max = Math.max(red, green, blue);
        switch (val) {
          case "red":
            return red === max;
          case "green":
            return green === max;
          case "blue":
            return blue === max;
        }
        return true;
      }
    },
    orderBy: "name",
    sortOrder: "asc",
    columns: {
      name: "Name",
      color: {
        displayName: "Color",
        template: "<span class=\"ui-color\" style=\"background-color:{{color}}\"></span>{%print($highlight(color))%}"
      },
      red: "Red",
      green: "Green",
      blue: "Blue",
      hue: "Hue",
      hslLight: "Light (HSL)",
      hslSaturation: "Saturation (HSL)",
      hsvSaturation: "Saturation (HSV)",
      hsvValue: "Value (HSV)"
    }
  });
```

Where the filtering view contains input elements with matching **name** properties:
```html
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
    <dt>
      <label>Dominance</label>
    </dt>
    <dd>
      <label for="red-dominance">Red</label>
      <input id="red-dominance" type="radio" name="dominance" value="red" />
      <label for="green-dominance">Green</label>
      <input id="green-dominance" type="radio" name="dominance" value="green" />
      <label for="blue-dominance">Blue</label>
      <input id="blue-dominance" type="radio" name="dominance" value="blue" />
    </dd>
  </dl>
```
The KingTable widget internally makes use of the Lodash **[filter](https://lodash.com/docs#filter)** function, to apply filters to collections.

## Other informations
Please refer to [implementing custom handlers](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Implementing-custom-filters), to know how custom event handlers can be implemented when using a custom filters view.