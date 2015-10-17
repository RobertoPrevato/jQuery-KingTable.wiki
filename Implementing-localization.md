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