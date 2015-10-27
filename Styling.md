This page is meant to provide some styling recommendations.

## Styling tables
In order to have good looking tables, it is recommended to specify the columns width, on the basis of the information displayed by the table. Of course, this is just an advice and it`s a subjective matter.
For example:
```less
#table-id {
  .king-table tr {
    th, td {
      padding: 5px 10px 2px 5px;
      &:nth-child(1) {
        width: 30px;
      }
      width: 160px;
      &:nth-child(2) {
        width: 200px;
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

