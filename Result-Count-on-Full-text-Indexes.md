This feature provides result counts for full-text indexes.
* Commit: [#18](https://github.com/graphfoundation/ongdb/pull/18)
* Release: [3.6](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Docs)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)

### Changes
- Adds procedures `db.index.fulltext.countNodes(<indexName>, <query>)` and `db.index.fulltext.countRelationships(<indexName>, <query>)`
- Both procedures return a single row `count` that contains the number of matching nodes xor relationships found from the query.


### Usage
Straightforward usage, first create a full-text index and then you will be able to call the `count` procedure. 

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