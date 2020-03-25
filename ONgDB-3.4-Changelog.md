## 3.4.15

### Cypher
* Spatial distance queries will now be solved by a NodeUniqueIndexSeekByRange instead of a NodeByLabelScan when an uniqueness constraint exists.
* Make the cost planner able to plan joins when the leaves contain additional variables from e.g. LOAD CSV.

### High Availability
* Resets HA slave state on InvalidEpochException