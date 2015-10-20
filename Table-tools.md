The KingTable widget allows to implement custom tools easily. Using the tools option, is possible to define new menus that will be displayed in the menu under the cog icon.

![Preview](http://ugrose.com/content/demos/kingtable/images/tools.gif)

This example shows how to add an export menu:
```js
  tools: function () {
    var self = this;
    return [
      {
        name: "Export",
        menu: {
          id: "export-menu",
          items: [
            {
              href: "/api/colors/export/csv",
              name: "Csv"
            },
            {
              href: "/api/colors/export/excel",
              name: "Excel"
            },
            {
              href: "/api/colors/export/json",
              name: "Json"
            }
          ]
        }
      }
    ];
  }
```

Menus can be defined in a declarative way, so the implementer can avoid to write html in most common cases, and sub menus are supported.

This example shows how to implement sub menus:
```js

```
Currently, the KingTable widget supports these kinds of 