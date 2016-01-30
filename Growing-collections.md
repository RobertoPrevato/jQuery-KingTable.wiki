This page describes the features that the KingTable widget offers to handle growing collections.

## Abstract
Imagine a collection of items that, on average, has one new insert every three seconds. Then, imagine an interface that displays a paginated table of these items, without handling this situation:
* A user opens an interface that loads the table: the table shows that the collection contains a total of **X** items, of which is currently displaying the first 20 (page 1, 20 items per page)
* The user spends 1 minute looking at the page, in the meanwhile 20 new items are added to the collection
* The user clicks on the "Next page" button, going to page 2.
* Without proper handling, the table would display the first 20 items that were displayed on the first page of 60 seconds before!

A possible solution to handle this situation would be to use WebSockets, keep a connection open, and automatically add the items to the clients' tables, as new items are inserted to the collection. Or, alternatively to WebSockets, using AJAX polling. But this would cause a really poor customer experience: since the rows would rapidly change on the page as the users are reading them, possibly distracting the users.

## Solution adopted for the KingTable
The solution adopted for the KingTable widget consists of the following: it allows to obtain a timestamp from the server, and to send back this timestamp at each request, so that the server logic can fetch only the items inserted after this time.
Upon refreshing a web page, or clicking the table "refresh" button, this timestamp is updated, so that the user can see the last items that were added to the collection. This way, even if a table has 20 new items every minute, the pagination doesn't change, until the user refreshes the page, or clicks on the refresh button.

