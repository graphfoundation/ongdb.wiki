These docs provide details on each feature and fix for a release. See the [Changelog](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog) for the ordered history of changes across releases.

## Features
The 3.6 release includes many feature enhancements and fixes that build on the prior 3.5 release.

### Single Property Sort on Multi-Property Sorted Node
This feature adds sort features to full-text indexes.

* Commit: [#17](https://github.com/graphfoundation/ongdb/pull/17)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)
* [Full Details](https://github.com/graphfoundation/ongdb/wiki/Single-Property-Sort-on-Multi-Property-Sorted-Node-Indexes)

#### Usage
Creating an index with sorts is very similar to creating a regular full-text index. Adding sorts is achieved by including a map defining the sorts:
```
CALL db.index.fulltext.createNodeIndex("sortIndex",["Person"],["name"], {}, {born: "LONG", height: "DOUBLE", name: "STRING"})
```
This call creates a full-text node index called `sortIndex` on the `Person` label. The empty map `{}` is an empty configuration map. The map `{born: "LONG", height: "DOUBLE", name: "STRING"}` configures which properties we can sort on. The keys (`born`, `height`, `name`) correspond to the property's name and the values (`LONG`, `DOUBLE`, `STRING`) correspond to the property's type on the nodes being indexed.   

This will create an index with the following properties:
* The index's name is `sortIndex`.
* All queries are done across the `Person` index.
* Querying `sortIndex` searches on the `name` property.
* Sorting queries can be performed on `name`, `born`, and `height`. 

Once the index is created and populated, one can run a query with sorting:
```
CALL db.index.fulltext.queryNodes("sortIndex", "john*", "born") YIELD node, score RETURN *
---------------------------------------------------------------------------------------------------------------
CALL db.index.fulltext.searchNodes("sortIndex", "john*", { sortBy: [{property:"born"}]}) YIELD node, score RETURN *
```

This runs a full-text `john*` query over `sortIndex` and then sorts the matching documents on their `born` property. Any documents (nodes) without a `born` property will be returned last in the list.

The order of the sort can be reversed by including an optional parameter `DESC`: 
```
CALL db.index.fulltext.queryNodes("sortIndex", "john*", "born", "DESC") YIELD node, score RETURN *
---------------------------------------------------------------------------------------------------------------
CALL db.index.fulltext.searchNodes("sortIndex", "john*", { sortBy: [{property:"born", direction: "DESC"}]}) YIELD node, score RETURN *
```

The usage is identical for full-text relationship indexes.


### Result Count on Full-text Indexes
This feature provides result counts for full-text indexes.

* Commit: [#18](https://github.com/graphfoundation/ongdb/pull/18)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)
* [Full Details](https://github.com/graphfoundation/ongdb/wiki/Result-Count-on-Full-text-Indexes)

#### Usage
Create a full-text index and then you will be able to call the `count` procedure. 

For example,
```
CALL db.index.fulltext.countNodes("countIndex", "*") YIELD count
RETURN count
```
would return the total number of nodes in the `countIndex` and

```
CALL db.index.fulltext.countNodes("countIndex", "john") YIELD count
RETURN count
```
would return the total number of nodes that are found when querying for the string `john`.

### Full-text search for numeric properties
This feature adds full-text support for numeric properties.

* Commit: [#25](https://github.com/graphfoundation/ongdb/pull/25)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)
* [Full Details](https://github.com/graphfoundation/ongdb/wiki/Full-text-search-for-numeric-properties)
#### Usage
There are no new procedures to use this new functionality, instead it is directly built into the full-text `query` procedures. To use it simply include a numeric property name when creating the index.

For example lets suppose we want to be able to search and sort on a property `born` on node label `Person`. We create the full-text index and include `born` in the properties. 

```
CALL db.index.fulltext.createNodeIndex("testIndex",["Person"],["name", "born], {}, {born: "LONG", name: "STRING"})
```

Once the index is created and populated you will be able to query for `Person` nodes using the `born` property like this:
```
CALL db.index.fulltext.queryNodes("testIndex", "197*") YIELD node, score RETURN *
```

This would return all `Person` nodes born in the 1970s. We could also sort these results if we wanted to:
```
CALL db.index.fulltext.queryNodes("testIndex", "197*", "born") YIELD node, score RETURN *
```

This query would return all `Person` nodes born in the 1970s, sorted from oldest to youngest.  

### Store Version 3.6
This feature adds Store Version 3.6 with the ability to migrate between 3.x and 3.6.

* Commit: [#24](https://github.com/graphfoundation/ongdb/pull/24)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)
* [Full Details](https://github.com/graphfoundation/ongdb/wiki/Store-Version-3.6)


## 3.6.1 Updates
The 3.6.1 release adds support for `skip/limit` pagination and multi-sorting on full-text indexes. These new features are exclusively supported by the new procedures `db.index.fulltext.searchNodes` and `db.index.fulltext.searchRelationships`. 


### 'Search' Procedures Added; 'Query' Procedures Deprecated 
The procedures `db.index.fulltext.queryNodes` and `db.index.fulltext.queryRelationships` have been deprecated for `db.index.fulltext.searchNodes` and `db.index.fulltext.searchRelationships` respectively. 

These `search` procedures make use of a configuration map instead of positional configuration parameters:
```
CALL db.index.fulltext.searchNodes("sortIndex", "john*", { sortBy: [{property:"born", direction: "ASC"}]}) YIELD node, score RETURN node, score
```
The configuration map `{ sortBy: [{property:"born", direction: "ASC"}]}` specifies that the query will be sorted on the property `born` with the direction "ASC". 

At this time the configuration map only uses three keys: 
* `sortBy` used to specify a list of sorts 
* `pageSize` used to specify the number of results per page
* `page` used to specify which page to retrieve.  


### Skip/Limit support for Full-text Indexes
The new `searchNodes` and `searchRelationships` procedures support `skip/limit` pagination for Full-text Indexes. It works in the same manner as the cypher keywords `SKIP` and `LIMIT` used to control the rows of a cypher query. Full-text queries can make use of both `skip` and `limit`, either one exclusively, or neither. 

To page query results simply use the keys `skip` and `limit` in the configuration map:
```
CALL db.index.fulltext.searchNodes("sortIndex", "john*", { skip: 10, limit: 1 }) YIELD node, score RETURN node, score
```
This would skip the first 10 results from the initial query, and then would return exactly 1 result after the first 10. When the `skip` exceeds the number of query results *no results will be returned.* 

Pagination can be combined with searches:
```
CALL db.index.fulltext.searchNodes("sortIndex", "john*", { sortBy: [{property:"born", direction: "ASC"}], skip: 10}) YIELD node, score RETURN node, score
```
the results will be both paged and sorted.


### Multi Property Sort on Multi-Property Sorted Node
Multi-sorting is now supported by Fulltext indexes made with multiple sorting properties. At query-time a list of sorts is provided which serve as continuous tie-breakers. 

Fulltext indexes with sort are created in their usual way. The `searchNodes/searchRelationships` procedures use the `sortBy` list of sorts to apply to the query: 

```
CALL db.index.fulltext.searchNodes("personIndex", "*", 
{sortBy: 
	[
		{property: "born", direction: "ASC"},
		{property: "name", direction: "DESC"}
	]
}) YIELD node, score RETURN *
```

Any query results that have the same `born` property will subsequently be sorted by their `name` in descending order. For example the above multi-sort query could have a result set like this:

```
├─────────────────────────────────────────────┼
│{"name":"Max von Sydow","born":1929}         │
├─────────────────────────────────────────────┼
│{"name":"Richard Harris","born":1930}        │
├─────────────────────────────────────────────┼
│{"name":"Gene Hackman","born":1930}          │
├─────────────────────────────────────────────┼
│{"name":"Clint Eastwood","born":1930}        │
├─────────────────────────────────────────────┼ 
``` 