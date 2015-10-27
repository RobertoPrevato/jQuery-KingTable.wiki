The KingTable widget supports custom views; and by default two kinds of view are enabled:
* table, which generates a _table_ element
* gallery, which generates a _ul_ element with values wrapped in _span_ elements

![Tools](http://ugrose.com/content/demos/kingtable/images/custom-views.gif)

Since the gallery mode requires some extra css in order to look nice, which depends on the displayed values, it may be desirable to disable it by default. To disable the gallery view, configure the KingTable globally, this way:

```js
$.KingTable.prototype.defaults.views = [
  { 
    name: I.t("voc.Table"), 
    value: "table" 
  }
];
```

