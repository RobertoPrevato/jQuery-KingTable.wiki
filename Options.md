## Constructor options
### initialize
Specify an initialize function to add custom initialization on top of the table core initialization.
* type: function

### data
Specify a collection of items that must be displayed by the KingTable; making it a fixed table.
* type: array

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
* default: true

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

## Raised events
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