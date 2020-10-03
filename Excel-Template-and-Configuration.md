This package supports reading a standard template from an excel file.  The following shows how to work with the template file and customization of the excel file you're reading from.  Again, it's assumed that you're using this excel template to create table and column lineage between a "target" and "source" set of tables and columns.

# Generate Excel Template

Use this syntax to create an excel file with the required sheets and columns.

```
from pyapacheatlas.readers import ExcelReader

ExcelReader.make_template("./my_file_path.xlsx")
```

# Excel Template Schema

The column headers discussed below and that you add are **CASE SENSITIVE**.

The excel template provides four sheets:

* TablesLineage - Used to define the Tables involved in this batch's column level lineage.
* ColumnsLineage - Used to define the Columns involved in this batch's column level lineage.
* EntityDefs - Used to quickly define one or many entity types and their additional attributes.
* BulkEntities - Used to create bulk entities without any complex lineage relationships.

## TablesLineage and ColumnsLineage tabs

The Tables and Columns sheets require a set of "Target" and "Source" excel columns.
* Target / Source table is the unique name of the table.
* Target / Source column is the column name on that respective table.  Its qualified name will `{Table}#{Column}`.
* Target / Source type are the pre-defined table type definitions.
* Process name is the unique name of the process being used to create the Target from the Source.
* Process type is the pre-defined type definition.
* Process name and type are only provided on the Tables sheet.
* Target / Source classifications are the table or column level classifications.  They are separated by semicolons (;) in the same cell.  This can be customized with the `ExcelConfiguration(separate
* A column Transformation is the expression that generated the column.  For example `a + b` or `CASE WHEN x=1 THEN ... ELSE ... END`.

In addition, you can provide **additional attributes** for the table or column by adding another column and using the "Target", "Source", or "Process" prefix.

For example, if you add a "Target data-type" attribute to the Columns sheet, the `parse_lineages` function would add that column's values to the generated Target entity's attributes.  It would appear as:

```
{
"attributes":{
  "name": "SomeName"
  "qualifiedName": "SomeQualifiedName",
  "data-type": "Value-from-cell"
  }
}
```

## BulkEntities tab

In this tab, you bulk load entities without creating a complex column or table level lineage between entities.  The most common use for this tab is to just upload a set of tables and their respective columns.  One row would represent a table and the multiple rows would represent a column.  In order to make that "relationship" happen, you must provide a `[Relationship] table` column and provide the qualified name of the table entity you defined earlier in the sheet.  Without that [Relationship] table column, the columns would be unattached.

A special note, be sure that your column and table types (as indicated by the `typeName` column) can accept a "Relationship Attribute" of "table" and "columns" as they are typically defined.  See the [Column Lineage: Hive Bridge Style](https://github.com/wjohnson/pyapacheatlas/wiki/Column-Lineage:-Hive-Bridge-Style) page for more details on relationships.


## Schema of Columns and Tables

When using the `parse_lineages` function, the order of columns or sheets does not matter.

Please note that the column names are **case sensitive** and should follow Java camelCase style.

```
COLUMNS Lineage SHEET [
    "Target table", "Target column", "Target classifications",
    "Source table", "Source column", "Source classifications",
    "transformation"
]

TABLES Lineage SHEET [
    "Target table", "Target type", "Target classifications",
    "Source table", "Source type", "Source classifications",
    "Process name", "Process type"
]
ENTITYDEF_TEMPLATE = [
    "Entity TypeName", "name", "description",
    "isOptional", "isUnique", "defaultValue",
    "typeName", "displayName", "valuesMinCount",
    "valuesMaxCount", "cardinality", "includeInNotification",
    "indexType", "isIndexable"
]
BULK ENTITIES TEMPLATE = [
    "typeName", "name", "qualifiedName", "classifications"
]
```

# Reading the Excel using the `parse_*` family of methods

The `parse_*` functions facilitates reading the excel file and extracting out the content into Python / Json objects.

* parse_lineages provides column and table level lineage from the respective tabs.
* parse_bulk_entities provides entities from the BulkEntities tab.
* parse_entity_defs provides type definitions from the EntityDefs tab.

See an end-to-end sample of column and table lineage at [samples/sample_excel.py](https://github.com/wjohnson/pyapacheatlas/blob/master/samples/end_to_end_excel_sample.py).

The example below demonstrates creating the template file, assuming it has been populated, reads in that file, and then prints the generated atlas entities.

```
import json

# PyApacheAtlas packages
from pyapacheatlas.scaffolding import column_lineage_scaffold # Create dummy types
from pyapacheatlas.readers import ExcelConfiguration, ExcelReader# Customize header prefixes (e.g. "Sink" rather than "Target") and sheet names

if __name__ == "__main__":

    # Create an empty excel template to be populated
    file_path = "./atlas_excel_template.xlsx"
    ExcelReader.make_template(file_path)

    # Populate the excel template manually.

    # Generate the base atlas type defs for the demo of table and column lineage
    atlas_type_defs = column_lineage_scaffold("demo", use_column_mapping=True)
    # Alternatively, you can get all atlas types via...
    # all_type_defs = client.get_all_typedefs()

    # Instantiate some required objects and generate the atlas entities!
    ec = ExcelConfiguration()
    reader = ExcelReader(ec)
    excel_results = reader.parse_lineages(file_path, atlas_type_defs, use_column_mapping=True)
    print(json.dumps(excel_results ,indent=2))

    # Be sure to clean up the excel file stored in file_path
```

## Reading the entity definitions with `parse_entity_defs`

The `parse_entity_defs` method provides a way to read in the EntityDefs sheet and build one or many entity type definitions.

The sheet provides you with the [Atlas Attribute Def](http://atlas.apache.org/api/v2/json_AtlasAttributeDef.html) schema (minus a few columns that don't make it into regular use) as an excel spreadsheet.  Each row represents one attribute of a given "Entity TypeName" (e.g. a SQL_Column or a Databricks_Table).  Some of the columns have default values that are geared toward attributes that are optional single strings.
* includeInNotification: False
* isIndexable: False
* isOptional: True
* isUnique: False
* valuesMaxCount: 1
* valuesMinCount: 0

# Customizing the Template and Excel Configuration

The `ExcelConfiguration` class provides the ability to customize how to read your Excel file.

When you instantiate the ExcelConfiguration, you can provide the following parameters:

* column_sheet: The name of the columns sheet.  Defaults to "Columns".
* table_sheet: The name of the table sheet.  Defaults to "Tables".
* entityDef_sheet: The name of the entity definition sheet.  Defaults to "EntityDefs".
* source_prefix:Defaults to "Source" and represents the prefix of the columns in Excel to be considered related to the source table or column.
* target_prefix: Defaults to "Target" and represents the prefix of the columns in Excel to be considered related to the target table or column.
* process_prefix: Defaults to "Process" and represents the prefix of the columns in Excel to be considered related to the table process.
* column_transformation_name: Defaults to "Transformation" and identifies the column that represents the transformation for a specific column.
* value_separator: Defaults to ';' (semi-colon) and provides the way multi-valued fields are parsed (currently only supported for classifications).

However, the suffixes for the required columns cannot be changed.  See [Schema of Columns and Tables](#schema-of-columns-and-tables).