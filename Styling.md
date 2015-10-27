This page is meant to provide some styling recommendations.

## Styling tables
In order to have good looking tables, it is recommended to specify the columns width to on the basis of the information that are displayed. Of course, this is just an advice and it`s a subjective matter.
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

