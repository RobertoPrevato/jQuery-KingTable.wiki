## Implementing localization
The KingTable widget requires an utility to implement client side localization, which is used to display proper names of buttons (_refresh, page number, results per page, etc._).
Currently only the included utility function, inside the file *i.js*, is supported; but soon I will add support for a more complex i18n js implementation.

Please refer to the [live demo](http://ugrose.com/content/demos/kingtable/index.html) and to the source code, to see a working example.

## Note about non-latin characters
The KingTable widget includes a String.compare JavaScript function, that supports sorting of most latin characters. I apologize for people using non-latin alphabets, but currently I am totally ignorant about non-latin characters. For example, I don't know any asian alphabet and I have no idea how they should be sorted.
On the positive side, I will soon add the possibility to implement them.
```js
    compare: function (a, b, order, options) {
      order = _.isNumber(order) ? order : (/^asc/i.test(order) ? 1 : -1);
      if (a && !b) return order;
      if (!a && b) return -order;
      if (!a && !b) return 0;
      if (a == b) return 0;

      var def = {
          characters: "AÁÀÂÄÃĀĂĄÃÅÆBCĆÇDEÈÉÊËĘFGHIÌÍÎÏJKLŁMNÑŃOÒÓÔÕÖØPQRSŚŠTUÙÚÛÜVWYÝŸZŹŻŽąàáâãäåæbcçćdeęèéêëfghiìíîïjklłmnñńoòóôõöøpqrsśštuùúûüvwyýÿzźżž",
          caseSensitive: false
```

## Implementing links to detail views
The KingTable offers options to generate automatically links to detailed views: *detailRoute* and *getIdProperty*.
The detail route is used to render an anchor tag pointing to a generated url, including the id. the getIdProperty is a function used to obtain the name of the property
that should be used to get the ids of collection items. By default, "id", "_id", "guid" or "_guid" properties are used (case insensitive).
```js
//example of go to details options:
$("#table-container").kingtable({
  url: "/api/products",
  detailRoute: "/api/product/" //generates links to details view, to: /api/product/{{id}}
});

$("#table-container").kingtable({
  url: "/api/products",
  detailRoute: "/api/product/", //generates links to details view, to: /api/product/{{foo}}
  getIdProperty: function () {
    return "foo";//returns the name of the property that must be read, to obtain the items id
  }
});
```

## How to make the height of the table body fixed
To make the height of the table body fixed, apply a style to its wrapper (_king-table-container_):
```css
.king-table-container {
  overflow-x: hidden;
  overflow-y: auto;
  height: 300px;    /* replace this line with the desired height */
}
```