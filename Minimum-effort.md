One of the main objectives of the KingTable widget, is to allow the implementation of administrative tables with the minimum amount of effort from the developer; especially on the client side.

For example, in order to obtain the table shown in the examples and in the demo, this is the amount of client code which is needed (for the most part, the display names of the columns):

```js
 $("#content").kingtable({
  id: "colors-table",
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