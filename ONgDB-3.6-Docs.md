These docs provide details on each feature and fix for a release. See the [Changelog](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog) for the ordered history of changes across releases.

## Features
The 3.6 release includes many feature enhancements and fixes that build on the prior 3.5 release.

### [Single Property Sort on Multi-Property Sorted Node](https://github.com/graphfoundation/ongdb/wiki/Single-Property-Sort-on-Multi-Property-Sorted-Node-Indexes)
This feature adds sort features to full-text indexes.

* Commit: [#17](https://github.com/graphfoundation/ongdb/pull/17)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)

#### Overview of changes:
- Updates the Fulltext procedures to include optional parameters for sorting (backwards compatible.)
- Adds sorting integration to Fulltext's underlying classes. Lucene operations, as well as the Lucene documents themselves, are updated for sorting.
- Updates SchemaDescriptor and its subclasses to have access to sortIds and sortTypes. Primarily relies on changes in the MultiTokenSchemaDescriptor to actuate event-based updates of sort properties.
- Updates procedure 'db.indexes' to include a `sortProperties` column.
- Sorting is persisted over restarts like other ongdb indexes. Updates how Fulltext indexes are internally stored on disk through `SchemaRuleSerialization`, updates the disk store format. Adds space for sortIds and sortTypes into the disk store format. 

#### Notes:
- The internal storage of Fulltext indexes changed. ONgDB cannot automatically migrate older Fulltext indexes to this newer Fulltext index format. The old Fulltext index will need to be deleted and a new Fulltext index will need to be created. Currently there is no way to migrate to or from this changed store format.

- The feature is available for both Node and Relationship Fulltext indexes.

- Implemented sort types are "LONG", "DOUBLE", and "STRING".  


#### Usage:
Creating an index with sorts is very similar to creating a regular Fulltext index. Adding sorts is achieved by including a map defining the sorts:
```
CALL db.index.fulltext.createNodeIndex("sortIndex",["Person"],["name"], {}, {born: "LONG", height: "DOUBLE", name: "STRING"})
```
This call creates a Fulltext node index called `sortIndex` on the `Person` label. The empty map `{}` is an empty configuration map. The map `{born: "LONG", height: "DOUBLE", name: "STRING"}` configures which properties we can sort on. The keys (`born`, `height`, `name`) correspond to the property's name and the values (`LONG`, `DOUBLE`, `STRING`) correspond to the property's type on the ONgDB nodes we are indexing.   

This will create an index with the following properties:
- The index's name is `sortIndex`.
- All queries are done across the `Person` index.
- Querying `sortIndex` searches on the `name` property.
- Sorting queries can be performed on `name`, `born`, and `height`. 


Once the index is created and populated, one can run a query with sorting:
```
CALL db.index.fulltext.queryNodes("sortIndex", "john*", "born") YIELD node, score RETURN *
```

This runs a Fulltext `john*` query over `sortIndex` and then sorts the matching documents on their `born` property. Any documents (nodes) without a `born` property will be returned last in the list.

We can reverse the order of the sort by including an optional parameter `DESC`: 
```
CALL db.index.fulltext.queryNodes("sortIndex", "john*", "born", "DESC") YIELD node, score RETURN *
```

The usage is identical for Fulltext relationship indexes.  



### [Result Count on Full-text Indexes](https://github.com/graphfoundation/ongdb/wiki/Result-Count-on-Full-text-Indexes)
This feature provides result counts for full-text indexes.

* Commit: [#18](https://github.com/graphfoundation/ongdb/pull/18)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)


#### Overview of changes:
- Adds procedures `db.index.fulltext.countNodes(<indexName>, <query>)` and `db.index.fulltext.countRelationships(<indexName>, <query>)`
- Both procedures return a single row `count` that contains the number of matching nodes xor relationships found from the query.


#### Usage:
Straightforward usage, first create a fulltext index and then you will be able to call the `count` procedure. 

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



### [Full-text search for numeric properties](https://github.com/graphfoundation/ongdb/wiki/Full-text-search-for-numeric-properties)
This feature adds full-text support for numeric properties.

* Commit: [#25](https://github.com/graphfoundation/ongdb/pull/25)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)

### [Store Version 3.6](https://github.com/graphfoundation/ongdb/wiki/Store-Version-3.6)
This feature adds Store Version 3.6 with the ability to migrate between 3.x and 3.6.

* Commit: [#24](https://github.com/graphfoundation/ongdb/pull/24)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)



