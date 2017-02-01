* [Constructor options](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#constructor-options)
* [Columns options](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#columns-options)
* [Events](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#events)
* [Defining new instantiable KingTable types](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#defining-new-instantiable-kingtable-types)
* [Overriding functions globally](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#overriding-functions-globally)
* [Client side export options](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#client-side-export-options)
* [Defining columns schema default by property name](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Options#defining-columns-schema-default-by-property-name)

## Constructor options
### initialize
Specify an initialize function to add custom initialization on top of the table core initialization.
* type: function

### id
When using the default Lodash connector (i.e. the functions to perform DOM manipulation using jQuery and Lodash libraries); it is possible to specify an id that will be assigned to the generated html element, holding the table.
* type: string
* default: null

### data
Allows to specify the collection of items that must be displayed by the KingTable; making it a fixed table.
* type: array

### columns
The jQuery-KingTable is designed to be propositive: it offers default values depending on the type of data structure it is going to display; while offering simple ways to customize the columns. The most common customization is to specify a display name for the columns. The name of the properties inside the columns option, must match the names of the items properties. Please refer to the section "columns options" for more information about the columns.
```js
$("#content").kingtable({
  url: "/api/colors",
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

### columnDefault
The default column schema to use as a base for each column.
* type: boolean
* default:
```js
  columnDefault: {
    name: '',
    type: 'Text',
    groupable: true,
    sortable: true,
    resizable: true,
    allowSearch: true,
    template: '##Name##',
    hidden: false
  },
```

### tools
Allows to define additional tools; that are added to the table tools menu. For information about this feature, refer to the [dedicated wiki page](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Table-tools).
* type: function

### views
The enabled views to display the results. For detailed information about how to implement custom views, refer to the [dedicated wiki page](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Custom-views).
* type: array
* default: [{ value: "table" }, { value: "gallery" }]

### extraViews
Allows to define additional views (i.e. ways to display the results), to add to the default ones (views option). For detailed information about how to implement custom views, refer to the [dedicated wiki page](https://github.com/RobertoPrevato/jQuery-KingTable/wiki/Custom-views).
```js
  extraViews: [
    {
      name: "Squares", // this is the display name of the view type
      value: "squares",
      getItemTemplate: function () {
        return "<li title=\"{{name}}\" style=\"background-color:{{color}}\"></li>";
      }
    }
  ]
```
**NB**: when defining a custom view, it is necessary to define also the view base template. It must be defined either inside a script element with id = "king-table-viewname"; or inside the $.KingTable.Templates property.

```js
//base template for: "squares" view
$.KingTable.Templates["king-table-squares"] = "<ul class=\"king-table-body squares\"></ul>";
```
* type: array
* default: null

### rowCount
Whether to display the row number or not.
* type: boolean
* default: true

### allowSearch
Whether to allow textual search or not.
* type: boolean
* default: true

### minSearchChars
The minimum number of characters to start a search, default 3.
* type: number
* default: 3

### searchDelay
Delay to start a search after the user stops typing into the search field, in milliseconds.
* type: number
* default: 50

### useQueryString
Whether to write and read filters inside the query string, or not. For usability, it is recommended to keep this option active.
* type: boolean
* default: false

### useLocalStorage
Whether to write and read some settings using the local storage.
* type: boolean
* default: true

### searchQueryString
The query string to use, when storing the search inside the query string. Note: when the multitable option is active; an unique client side identifier is added to the name; in order to support multiple tables in the same page.
* type: string
* default: "search"

### resultsPerPageQueryString
The query string to use, when storing the results per page inside the query string. Note: when the multitable option is active; an unique client side identifier is added to the name; in order to support multiple tables in the same page.
* type: string
* default: "size"

### resultsPerPageStorageKey
The local storage key, to use when storing the results per page settings.
* type: string
* default: "kt-results-per-page"

### pageQueryString
The query string to use, when storing the page number inside the query string. Note: when the multitable option is active; an unique client side identifier is added to the name; in order to support multiple tables in the same page.
* type: string
* default: "page"

### page
Default first page.
* type: number
* default: 1

### resultsPerPage
Default page size.
* type: number
* default: 30

### resultsPerPageSelect
Permits to specify the options of the results per page select. It is recommended to not use too big numbers; since this slows down the DOM manipulation, when injecting the generated rows into the table body.
* type: array
* default: [10, 30, 50, 100]

### autoHighlightSearchProperties
Whether to automatically highlight values after a search, or not.
* type: boolean
* default: true

### getIdProperty
Allows to specify a function that returns the name of the id property of displayed objects. By default; these properties will be looked for inside the table collection: "id", "_id", "guid", "_guid".
* type: function

Example:
```js
$("#content").kingtable({
  getIdProperty: function () {
    return "foo";
  }
});
```

## Columns options
The following list describes the available columns options:
### displayName
The name that should be displayed inside the table header. By default, if not specified, the object property name is used. When instantiating a KingTable, it is possible to pass just the display name as column schema.
* type: string
* default: == property name

### type
Allows to define the column type; used by the object KingTable.Schemas.DefaultByType. Beware that this value doesn't represent the default JavaScript types, but something more descriptive. For example, in javascript typeof [] gives "Object"; but the KingTable object analyzer is more specific, and returns "array" as property type. When obtaining the columns schema; the KingTable first  analyzes the structure of the first item inside its collection; then applies the default properties by found type.
* type: string
* default: "Text"
The object KingTable.Schemas.DefaultByType is meant to be extended with custom logic; following what is returned by the default object analyzer.
```js
//example: the default boolean schema for the jQuery-KingTable-Lodash connector
_.extend(KingTable.Schemas.DefaultByType, {
  boolean: function (columnSchema, objSchema) {
    var editable = this.editableCheckboxes;
    return {
      sortable: true,
      template: '<input class="ajax-checkbox" name="' + columnSchema.name + '" type="checkbox"{% if(' + columnSchema.name + ') {%} checked="checked"{% } %}' + (editable ? '' : ' disabled="disabled" readonly="readonly"') + ' />',
      position: 990
    };
  }
});
```

### sortFunction
Allows to specify a sort function to be used when sorting the items by a specific property. 
* type: function
* default: undefined

**Remarks:** 
* client side sorting is only used for fixed tables that can be paginated client side.
* the sorting function must be a regular JavaScript sort function
* the sort function must return the items in ascending order - descending order is handled internally by the library

_Example_:
```js
var table = window.kingtable = new $.KingTable({
  id: "operations-table",
  $el: $("#content"),
  data: [
    { name: "A", price: "$ 50.00"},
    { name: "B", price: "$ 20.40"},
    { name: "C", price: "$ 10.40"},
    { name: "D", price: "$ 30.21"},
    { name: "E", price: "$ 40.50"},
    { name: "F", price: "$ 6.50" },
    { name: "G", price: "$ 140.50"}
  ],
  orderBy: "name",
  sortOrder: "asc",
  columns: {
    name: "Name",
    price: {
      name: "Price",
      sortFunction: function (a, b) {
        // NB: return in ascending order (array is reversed automatically for descending order)
        var priceOne = parseFloat(a.price.replace(/[^\d\.]/g, "")),
            priceTwo = parseFloat(b.price.replace(/[^\d\.]/g, ""));
        if (priceOne > priceTwo) return 1;
        if (priceOne < priceTwo) return -1;
        return 0;
      }
    }
  }
});
```

### groupable
Whether this column should allow for grouping, or not. (Grouping feature is not implemented, yet)
* type: boolean
* default: true

### sortable
Whether this column should allow for sorting, or not.
* type: boolean
* default: true

### resizable
Whether this column should allow for resizing, or not.
* type: boolean
* default: true

### allowSearch
Whether this column should allow for searching into its property, or not. Please beware that the search is performed client side, only for fixed tables. Tables that require server side pagination, require the search to be performed server side, too (since the pagination depends upon the array of possible results)
* type: boolean
* default: true

### template
When using the default Lodash connector, the HTML template to use when building the table rows. The ##Name## placeholder is replaced with the property name.
* type: string
* default: "##Name##"

### hidden
Whether this column should be displayed, or not.
* type: boolean
* default: false

## Events
The jQuery-KingTable plugin make use of the events object, taken from the Backbone library. It is possible to define custom events and register custom event handlers.
The default events raised by the KingTable are:
### "missing-data"
Raised when the server is not returning any object during the first ajax call; when the table need to know the items data structure; in order to build itself (e.g. columns).

### "error"
Raised when an error occurs, by default only while fetching data (i.e. after an AJAX call).
```js
$("#content").kingtable({
  url: "/api/something"
});
//how to register a custom event handler to the error event:
var table = $("#content").data("king-table");
table.on("error", function () {
  
});
```

### "dispose"
Raised when an instance of KingTable is disposed.

### "search-qs-change"
Raised when the search query string changes, because the user modified the url by typing into the browser url field.

## Defining new instantiable KingTable types
The jQuery-KingTable plugin make use of the extend function, taken from the Backbone library. It is possible to obtain a new instantiable function, with overridden properties; calling the extend function of the KingTable object.
```js
var childtable = $.KingTable.extend({
  mixinAjaxPostData: function () {
    //overrides the base mixinAjaxPostData
  }
});
var instance = new childtable({
  url: "..."
});
```

## Overriding functions globally
The KingTable objects are all accessible, and this is intentional, to allow programmers override default functions, when needed. Default functions can be overridden this way:
```js
(function () {
  //loading the kingtable core module, defined using R.js
  var kingtable = R("kingtable-core");
  //changing its prototype, for example:
  kingtable.prototype.coreInit = function () {};

  //or... using the reference stored inside jQuery
  $.KingTable.prototype.coreInit = function () {};
})();
```

## Defining columns schema default by property name
As described above, the KingTable is designed to propose a default structure, just by analyzing its input collection (convention over configuration). To offer more control to the programmer, it features two objects to define columns schemas:
* KingTable.Schemas.DefaultByType
* KingTable.Schemas.DefaultByName

They are both meant to be extended by the programmer who is using the KingTable widget; to define default schemas to follow personal conventions; preferences.
```js
//example: defining a default column schema by names
_.extend(KingTable.Schemas.DefaultByName, {
  someName: {
    searchable: false
  },
  foo: {
    hidden: true
  }
});

//example: the default boolean schema for the jQuery-KingTable-Lodash connector
_.extend(KingTable.Schemas.DefaultByType, {
  boolean: function (columnSchema, objSchema) {
    var editable = this.editableCheckboxes;
    return {
      sortable: true,
      template: '<input class="ajax-checkbox" name="' + columnSchema.name + '" type="checkbox"{% if(' + columnSchema.name + ') {%} checked="checked"{% } %}' + (editable ? '' : ' disabled="disabled" readonly="readonly"') + ' />',
      position: 990
    };
  }
});
```

## Client side export options
### exportFormats
Allows to specify the client side export formats. 
This example shows how to add a new, custom export format:
```js
  //parameter to kingtable constructor:
  exportFormats: [{
    name: "Display name",
    format: ".foo",
    type: "text/foo",    // mime type
    handler: function (rows) {
      //this function is called in the context of the kingtable, 
      //and must return the contents 
      return "foo";
    }
  }].concat($.KingTable.prototype.defaults.exportFormats)
```

This example shows how to disable client side export formats:
```js
  exportFormats: null
```

### collectionName
Allows to specify the name of the collection, that is used by the export feature when generating files dynamically.
* type: string

### entityName
Allows to specify the name of the item object; that is used by the export feature when exporting to xml.
* type: string

### entityUseProperties
Allows to specify that properties should be used, instead of elements, to serialize values into xml.
For example:
```xml
  <!-- if entityUseProperties == true -->
  <color name="Absolute Zero" 
    color="#0048BA" 
    red="0%" green="28%" blue="73%" 
    hue="217°" hsllight="37%" hslsaturation="100%"
    hsvsaturation="100%" hsvvalue="73%">
  </color>

  <!-- if !entityUseProperties -->
  <item>
    <name>Absolute Zero</name>
    <color>#0048BA</color>
    <red>0%</red>
    <green>28%</green>
    <blue>73%</blue>
    <hue>217°</hue>
    <hsllight>37%</hsllight>
    <hsvsaturation>100%</hsvsaturation>
    <hslsaturation>100%</hslsaturation>
    <hsvvalue>73%</hsvvalue>
  </item>
```
* type: boolean
* default: undefined

### prettyXml
Whether to prettify xml during export, or not (adds indentation).
* type: boolean
* default: true

### csvOptions
Options to use during csv serialization.
* type: object
* default: {}

For example, since Microsoft Excel works better when specifying the separator, it may be interesting to:
```js
  csvOptions: {
    addSeparatorLine: true // will add the sep:, line at the beginning of file
  }
```
Or even make the setting default:
```js
  $.KingTable.prototype.defaults.csvOptions = {
    addSeparatorLine: true // will add the sep:, line at the beginning of file
  };
```

Or, to change the separator:
```js
  csvOptions: {
    separator: "|"
  }
```

### exportHiddenProperties
Whether to include hidden columns in the export files, or not.
* type: boolean
* default: false