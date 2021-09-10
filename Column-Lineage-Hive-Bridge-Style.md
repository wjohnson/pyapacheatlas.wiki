This package creates column lineages based on the hive bridge style.  That includes:

* A Table entity
* A Column entity
* A relationship type that defines a...
  * `columns` relationship attribute on the Table 
  * `table` relationship attribute on the Column
* A Table Lineage process (inputs and outputs are tables)
* A Column Lineage process (inputs and outputs are columns)
* A relationship type that defines a...
  * `columnLineages` relationship attribute on the Table Lineage Process
  * `query` relationship attribute on the Column Lineage Process

The diagram below illustrates the entities and relationships.

![Hive Bridge Style Column Lineage](https://github.com/wjohnson/pyapacheatlas/blob/master/docs/img/column_lineage_scaffolding.png)

