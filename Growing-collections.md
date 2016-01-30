This page describes the features that the KingTable widget offers to handle growing collections.

## Abstract
Imagine a collection of items that, on average, has one new insert every three seconds. Then, imagine an interface that displays a paginated table of these items, without handling this situation:
* A user opens an interface that loads the table: the interface shows that the collection contains a total of **X** items, of which is currently displaying the first 20 (page 1, 20 items per page)
* The user spends 1 minute looking at the page, in the meanwhile 20 new items are added to the collection
* The user clicks on the "Next page" button, going to page 2
* Without proper handling, the table would display the first 20 items that were displayed on the first page, of 60 seconds before!

A possible solution to handle this situation would be to use WebSockets, keep a connection open, and automatically add the items to the clients' tables, as new items are inserted to the collection. Or, alternatively to WebSockets, using AJAX polling. But this would cause a really poor customer experience: since the rows would rapidly change on the page as the users are reading them.

## Solution adopted for the KingTable
The solution adopted for the KingTable widget consists of a `timestamp` filter: it allows to obtain a timestamp from the server response, and to send this timestamp at each request, so that the server logic can fetch only the items inserted after a certain time.
This way, even if a table has 20 new items every minute, the pagination doesn't change until the user actively refreshes the page, or clicks on the refresh button. Upon refreshing a web page, or clicking the table "refresh" button, this timestamp filter is deleted from the client, so that the user can see the last items that were added to the collection.

## How to return the timestamp from the server
The KingTable widget supports different ways to obtain a timestamp from the server:
* using a response header: "X-Timestamp", "Timestamp" or "Date"
* adding a property to the catalog object: "date", "timestamp" or "time"
The properties of the catalog object have precedence over response headers.
The timestamp is obtained from the response of requests used to fetch items.

## How the timestamp is sent back to the server
Once the KingTable widget receives a timestamp from the server, it includes the same timestamp at each subsequent web request, among the posted parameters, using "timestamp" as parameter name. Upon refresh, the timestamp is removed from the client side, so the latest items are fetched from the server.

## How the server logic should handle the timestamp
When the server receives a web request to fetch items, it should handle the timestamp coming from client side as any other filter, returning only those items that were inserted _after_ this timestamp. If the timestamp is not included in the web request, it should ignore it (no filter).

## About the usage in the query string
Unlike other filters (page number, page size, search), the timestamp filter is not included in the query string of the page. Even if this would allow to obtain the exact same results when sending a url, storing a bookmark, or refreshing the page with F5; it could be easily confusing and produce undesired results.