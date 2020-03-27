This feature adds sort features to full-text indexes.

### Release
* Commit: [#17](https://github.com/graphfoundation/ongdb/pull/17)
* Full: [3.6](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Docs)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)

### Changes
* Updates the full-text procedures to include optional parameters for sorting (backwards compatible.)
* Adds sorting integration to full-text's underlying classes. Lucene operations, as well as the Lucene documents themselves, are updated for sorting.
* Updates SchemaDescriptor and its subclasses to have access to sortIds and sortTypes. Primarily relies on changes in the MultiTokenSchemaDescriptor to actuate event-based updates of sort properties.
* Updates procedure 'db.indexes' to include a `sortProperties` column.
* Sorting is persisted over restarts like other indexes. Updates how full-text indexes are internally stored on disk through `SchemaRuleSerialization`, updates the store format. Adds space for sortIds and sortTypes into the store format. 

### Notes
* The internal storage of full-text indexes has changed. A migration of older full-text indexes is required to this newer full-text index format which will occur automatically when upgrading. During the upgrade, the old full-text index will be deleted and a new full-text index will be created.
* The feature is available for both Node and Relationship full-text indexes.
* Implemented sort types are `LONG`, `DOUBLE`, and `STRING`.

### Usage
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
```

This runs a full-text `john*` query over `sortIndex` and then sorts the matching documents on their `born` property. Any documents (nodes) without a `born` property will be returned last in the list.

The order of the sort can be reversed by including an optional parameter `DESC`: 
```
CALL db.index.fulltext.queryNodes("sortIndex", "john*", "born", "DESC") YIELD node, score RETURN *
```

The usage is identical for full-text relationship indexes.