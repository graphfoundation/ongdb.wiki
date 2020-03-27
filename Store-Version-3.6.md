This feature adds Store Version 3.6 with the ability to migrate between 3.x and 3.6.

### Release
* Commit: [#25](https://github.com/graphfoundation/ongdb/pull/25)
* Full: [3.6](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Docs)
* Available: [3.6.0.M1](https://github.com/graphfoundation/ongdb/wiki/ONgDB-3.6-Changelog#360m1)

### Changes
* The addition of a Store Version for 3.6 (includes a separate version for Standard and HighLimit)
* Adds a SORT capability
* Updates the SchemaRuleSerialization to write MultiTokenSchemaDescriptors with 4 added bytes (total) for the number of sortIds and number of sortTypes.
* Compatibility between the older schema store versions and our new 3.6 version. Version compatibility supported by reading both the old store format and the new store format. Keep in mind this is not a true store migration!
* Updates tests for added store version 3.6 and adds new tests for the SORT capability.