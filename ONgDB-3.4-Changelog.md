## 3.4.17

### Cypher-shell version
* 1.1.12

### Kernel
* Upgrade commons-compress to 1.19

### Cypher
* Fixed an IDP planner edge case where complex joins fail to find a solution due to the presence of ignored argument variables
* Added a nicer error message if the planner fails to find a plan

### Browser
* Drag and drop cypher and grass files anywhere to import
* Detect operating enviromentments more generically
* Upgrade neo4j-driver to 1.7.5
* Handle Infinity and -Infinity results correctly
* Now displaying clickable urls in table and graph views
* Export `:history`
* Give user more connection feedback + add connection timeout configuration
* Export query result records as JSON
* Support additional `:param` definition. See `:help params` in neo4j-browser for instructions.
* Use GraphQL version of Relate-API when available (in Neo4j Desktop)
* UI fixes on `:server user add` and `:server user list` commands
* Fix regression in write-code guide name
* Revert "Use GraphQL version of Relate-API when available (in Neo4j Desktop)"
* More robust `:server change-password` in a clustered system
* Request discovery endpoint in cloud env
* Fix various UI glitches
* Don’t auto-connect without credentials
* Bring back JSON data export
* Fix "Force password change" on `:server` user add

### Cypher Shell
* Fixes issue where cypher-shell would hang if it was run with the timeout command from inside a shell script.
  * Only prompt if interactive input is available
  * Prompt directly to `/dev/tty` if `stdout` is redirected
  * Prompt to `/dev/null` if no tty is available
  * If only username is given, but not password, prompt directly before attempting to connect

## 3.4.16

### Kernel
* Monotonic time tracking for transaction termination monitor

### Cypher
* Upgrade Apache Shiro to 1.4.1 to mitigate DoS vulnerability
* Allows queries like `MATCH (n) WHERE id(n)=20.0 RETURN n` to return the node with the id 20.

### Packaging
* Fixed parsing of neo4j.conf on Windows to allow users to specify additional jvm arguments such as jdk.serialFilter.

### Misc
* Optionally use jdk.serialFilter to avoid java serialization exploits

## 3.4.15

### Cypher
* Spatial distance queries will now be solved by a NodeUniqueIndexSeekByRange instead of a NodeByLabelScan when an uniqueness constraint exists.
* Make the cost planner able to plan joins when the leaves contain additional variables from e.g. LOAD CSV.

### High Availability
* Resets HA slave state on InvalidEpochException