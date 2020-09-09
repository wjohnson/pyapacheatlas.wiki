Welcome to the pyapacheatlas wiki!

The purpose of this package is to make it easy to take an Excel (or other files later on) "dump" of Target and Source tables and provides table and column level lineage support, all without having to dive too deep on the Atlas API.

The package is broken up into several submodules:

* auth
  * Provides ServicePrincipal (Microsoft) and Basic authentication support
* core
  * Provides an `AtlasClient` to your Apache Atlas server
  * Provides `AtlasEntity` type to make it easier to work with an Entity.
  * Provides Entity and Relationship TypeDef support.
  * Provides a "What If" validator to help check if your entities are valid against a provided set of type defs.
* readers
  * The `ExcelReader` class provides the `parse_lineages` function that orchestrates the reading and processing of your excel "dump" for column and table lineages.  You can also `parse_bulk_entities` or `parse_entity_defs` to extract entities or their definitions, respectively.
  * The `ExcelReader` also provides a quick template with the `ExcelReader.make_template(filepath)` method.
* scaffolding
  * Create a type definition "payload" that provides the table, column, table lineage process, column lineage process, table to column relationship, and table lineage to column lineage relationship.  `from pyapacheatlas.scaffolding import column_lineage_scaffolding`