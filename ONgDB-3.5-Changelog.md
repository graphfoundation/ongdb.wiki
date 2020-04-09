## 3.5.17

### Kernel
* Fix a bug in DETACH DELETE on dense nodes that could lead to inconsistencies.
* Fix a bug where DETACH DELETE would not lock the relationships being deleted, allowing overlapping transactions to make changes, such as property updates and chain linkage changes, to those records, which could lead to inconsistencies.

### Cypher
* Fixed a bug where shadowed variable from outer scope would be accessible inside list comprehension when combined with aggregating function.
* Parsing or compilation related errors are now also logged in the query log.

### Cypher-shell version
* 1.1.13


## 3.5.16

### Kernel
* Fix a problem where the combination of parallel `apoc.periodic.iterate`, and `dbms.logs.query.parameter_logging_enabled=true`, could lead to a JVM crash.
* Last line in the configuration file is no longer ignored if there is a missing new line.
* Add jvm argument, `-Dorg.neo4j.kernel.impl.storemigration.participant.StoreMigrator.migration_threads=<nbrOfThreads>`, to set number of threads used to read and write when upgrading store. By setting a lower value the contention on disk can be reduced. Default value is the number of processors available to the process.
Fix bug where store upgrade could see `IndexOutOfBoundsException` when upgrading store that was much larger than available memory.