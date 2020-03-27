This feature adds full-text support for numeric indexes.

### Release
* Commit: [#25](https://github.com/graphfoundation/ongdb/pull/25)
* Full: [3.6](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Docs)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)

### Changes
* This feature provides support for numeric full-text searching.
* We introduced the ability to full-text index node/relationship properties that are numeric (integers and floating point numbers). This is useful as it allows indexing numeric values as strings, making them searchable, but also still being able to sort on them numerically. 
* Commit: [#25](https://github.com/graphfoundation/ongdb/pull/25)
* Available: 3.6.0.M1


### Usage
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