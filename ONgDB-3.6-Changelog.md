The change log captures summary details for each release. Checkout the [Docs](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-DOcs) for more details.

## 3.6.0

### Packaging
* Fixes windows startup issue.

### Cypher Shell
* 1.1.13

### Browser
* Update to 4.0.8

## 3.6.0.RC1

### Kernel
* Update shiro to 1.5.2 to fix BlackDuck warning.
* Fix a bug where a large aligned allocation may end up extending beyond the end of the grab area.

### Cypher Shell
* Adds result streaming for explicit transactions.

### Browser
* Update to 4.0.6

## 3.6.0.M2

### Kernel
* Fix a bug in DETACH DELETE on dense nodes that could lead to inconsistencies.
* Fix a bug where DETACH DELETE would not lock the relationships being deleted, allowing overlapping transactions to make changes, such as property updates and chain linkage changes, to those records, which could lead to inconsistencies.

### Cypher
* Fixed a bug where shadowed variable from outer scope would be accessible inside list comprehension when combined with aggregating function.
* Parsing or compilation related errors are now also logged in the query log.

### Packaging
* Changed `groupId` to `org.graphfoundation.ongdb` from `org.neo4j`
* Changed `artifactId` to `ongdb-*` from `neo4j-*`
* Released artifacts to [Maven Central](https://search.maven.org/search?q=org.graphfoundation)

## 3.6.0.M1

### Kernel
* Single Property Sort on Multi-Property Sorted Node Indexes [...](https://github.com/graphfoundation/ongdb/wiki/Single-Property-Sort-on-Multi-Property-Sorted-Node-Indexes)
* Result Count on Full-text Indexes [...](https://github.com/graphfoundation/ongdb/wiki/Result-Count-on-Full-text-Indexes)
* Full text search for numeric properties [...](https://github.com/graphfoundation/ongdb/wiki/Full-text-search-for-numeric-properties)
* Store format change to support sortable indexes [...](https://github.com/graphfoundation/ongdb/wiki/Store-Version-3.6)
