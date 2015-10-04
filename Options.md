## Constructor options
### initialize
Specify an initialize function to add custom initialization on top of the table core initialization.
* type: function

### data
Specify a collection of items that must be displayed by the KingTable; making it a fixed table.
* type: array

### rowCount
Whether to display the row number or not, default true.
* type: boolean

### allowSearch
Whether to allow textual search or not, default true.
* type: boolean

## Extending
The jQuery-KingTable plugin make use of the extend function, taken from the Backbone library. It is possible to obtain a new instantiable function, with overridden properties; calling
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