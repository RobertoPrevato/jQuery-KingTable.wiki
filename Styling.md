This page is meant to provide some styling recommendations.

## Styling tables
In order to have good looking tables, it is recommended to specify the columns width, on the basis of the information displayed by the table.
The default Lodash plugin, generates HTML tables with header cells having a class matching the property name of displayed objects. The property names are formatted, so that camelCase properties get replaced into "camel-case".
For example:
```html
  <th class="name sortable">...</th>
  <th class="hsl-light sortable">...</th>
  <th class="hsv-saturation sortable">...</th>
```
```less
#table-id {
  .king-table tr {
    th, td {
      padding: 5px 10px 2px 5px;
      &.hsl-light {
        width: 30px;
      }
      width: 160px;
      &:hsv-saturation {
        width: 80px;
      }
    }
  }
}
```

## Styling gallery views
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

