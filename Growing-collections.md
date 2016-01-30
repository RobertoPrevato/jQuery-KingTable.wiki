This page describes the features that KingTable widget offer to handle growing collections.

## Abstract
Imagine a collection of items that, on average, has one new insert every three seconds. Then, imagine an interface that displays a paginated table of these items, without handling this situation:
* A user opens an interface that loads the table: the table shows that the collection contains a total of X items, of which is currently displaying the first 20 items (page 1, 20 items per page)
* The user spends 1 minute looking at the page, in the meanwhile 20 new items are added to the collection
* The user clicks on the "Next page" button, going to page 2.
* Without proper handling, the table would display the first 20 items that were displayed on the first page of 60 seconds before!

A possible solution to handle this situation would be to use WebSockets, keep a connection open, and automatically add the items to the clients' tables, as new items are inserted to the collection. But this would cause a really poor customer experience: since the rows would rapidly change on the page as the users are reading them, possibly distracting the users.
