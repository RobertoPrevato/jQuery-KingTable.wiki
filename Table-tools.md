The KingTable widget allows to implement custom tools easily. Using the tools option, is possible to define new menus that will be displayed in the menu under the cog icon.

![Tools](http://ugrose.com/content/demos/kingtable/images/tools.gif)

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
  tools: function () {
    var self = this;
    return [
      {
        name: "Something",
        menu: {
          id: "some-menu",
          items: [
            {
              name: "Lorem"
            },
            {
              name: "Ipsum"
            },
            {
              name: "Dolor",
              menu: {
                items: [
                  {
                    name: "Sit"
                  },
                  {
                    name: "Amet"
                  },
                  {
                    name: "Consectetur"
                  }
                ]
              }
            }
          ]
        }
      }
    ];
  }
```

![Submenus](http://ugrose.com/content/demos/kingtable/images/submenus.png)

Currently, the KingTable widget supports these kinds of menu items:
```js
  // generates a span with tabindex=0 (keyboard navigable)
  {
    name: "Display name"
  },

  // generates an anchor tag:
  {
    href: "/href/",
    name: "Display name"
  },

  // generates a label and a checkbox:
  {
    name: "Display name",
    checked: true,
    type: "checkbox",
    attr: { // any attribute to add to the generated html
      "name": "input-attribute",  // input attribute
      "class": "visibility-check"
    }
  },

  // generates a label and a radio:
  {
    name: "Display name",
    checked: true,
    type: "radio",
    value: "some-value", // this is the radio value; and is required
    attr: { // any attribute to add to the generated html
      "name": "input-attribute",  // input attribute
      "class": "visibility-check"
    }
  },

```