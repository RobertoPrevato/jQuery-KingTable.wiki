The KingTable widget allows to implement custom tools easily. Using the tools option, is possible to define new menus that will be displayed in the menu under the cog icon.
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

![Preview](http://ugrose.com/content/demos/kingtable/images/tools.gif)