The KingTable widget supports custom views; and by default two kinds of view are enabled:
* table, which generates a _table_ element
* gallery, which generates a _ul_ element

![Tools](http://ugrose.com/content/demos/kingtable/images/custom-views.gif)

Since the gallery view requires some extra css in order to look nice, which depends on the displayed values, it may be desirable to disable it by default. To disable the gallery view, configure the KingTable globally, this way:

```js
$.KingTable.prototype.defaults.views = [
  { 
    name: I.t("voc.Table"), 
    value: "table" 
  }
];
```

## How to style the gallery view
It is recommended to style the gallery view in such a way that generated elements occupy the same space on the page. For example:
```less
#my-table {
  .king-table-gallery > ul > li {
    width: 100px;
    > span {
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }
  }
}
```
