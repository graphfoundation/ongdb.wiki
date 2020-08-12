## 3.5.19

### Kernel
* Includes store file name in version/ids debug.log printout
* The `BatchInserter` now honors the `dbms.read_only` setting. Furthermore, read-only batch inserters are faster to shut down because they don't rebuild indexes.
* Fixes issue where created indexes would stop being resampled after restart

### Cypher
* Planner bug fix to avoid cases where the planner gives up without considering all possible plans


## 3.5.18

### Kernel
* Fixes a bug that in rare cases can lead to a JVM crash with a `sysmalloc: Assertion` or `SIGSEGV` error message.
* Includes NodeRecord in dynamic label record load error
* Attempting to create a full-text index with a non-existent analyser will now fail the creating query, instead of failing at commit time.
* Fixes issue shrinking high_limit double-unit record back to single-unit

### Cypher
* Update Apache Shiro to 1.5.2 to fix BlackDuck warning

### Docker
* Removed docker specific configuration overrides incompatible with windows networking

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