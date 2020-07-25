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
  * The `excel` module provides the `from_excel` function that orchestrates the reading and processing of your excel "dump".
* scaffolding
  * Create an excel file that provides the required sheets and columns `from pyapacheatlas.scaffolding.templates import excel_template`.
  * Create a type definition "payload" that provides the table, column, table lineage process, column lineage process, table to column relationship, and table lineage to column lineage relationship.  `from pyapacheatlas.scaffolding import column_lineage_scaffolding`