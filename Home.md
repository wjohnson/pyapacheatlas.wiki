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
  * A reader is a class that aides in extracting entities and types from standardized formats. Currently, the `ExcelReader` is the only provided reader. 
 However, the `Reader` base class could be used to transform python dictionaries if you look at the implementation.
  * A reader has a few standardized methods that take in a template that you have filled in and produces a batch of entities or type defintions.
  * The `parse_lineages` function that orchestrates the reading and processing of your excel "dump" for column and table lineages.  
  * You can also `parse_bulk_entities` or `parse_entity_defs` to extract entities or their definitions, respectively.
  * Finally, you can `parse_update_lineages` to link (i.e. assign lineage) two existing entities by creating a `Process` entity.
  * The `ExcelReader` also provides a quick template with the `ExcelReader.make_template(filepath)` method.
* scaffolding
  * Create a type definition "payload" that provides the table, column, table lineage process, column lineage process, table to column relationship, and table lineage to column lineage relationship.  `from pyapacheatlas.scaffolding import column_lineage_scaffolding`