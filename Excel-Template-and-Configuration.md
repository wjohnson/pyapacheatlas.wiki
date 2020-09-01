This package supports reading a standard template from an excel file.  The following shows how to work with the template file and customization of the excel file you're reading from.  Again, it's assumed that you're using this excel template to create table and column lineage between a "target" and "source" set of tables and columns.

# Generate Excel Template

Use this syntax to create an excel file with the required sheets and columns.

```
from pyapacheatlas.scaffolding.templates import excel_template

excel_template("./my_file_path.xlsx")
```

# Excel Template Schema

The column headers discussed below and that you add are **CASE SENSITIVE**.

The excel template provides three sheets:

* Tables - Used to define the Tables involved in this batch's column level lineage.
* Columns - Used to define the Columns involved in this batch's column level lineage.
* EntityDefs - Used to quickly define one or many entity types and their additional attributes.

The Tables and Columns sheets require a set of "Target" and "Source" excel columns.
* Target / Source Table is the unique name of the table.
* Target / Source Column is the column name on that respective table.  Its qualified name will `{Table}#{Column}`.
* Target Type and Source Type are the pre-defined table type definitions.
* Process Name is the unique name of the process being used to create the Target from the Source.
* Process Type is the pre-defined type definition.
* Process Name and Type are only provided on the Tables sheet.
* Target / Source Classifications are the table or column level classifications.  They are separated by semicolons (;) in the same cell.
* A column Transformation is the expression that generated the column.  For example `a + b` or `CASE WHEN x=1 THEN ... ELSE ... END`.

In addition, you can provide **additional attributes** for the table or column by adding another column and using the "Target", "Source", or "Process" prefix.

For example, if you add a "Target data-type" attribute to the Columns sheet, the `from_excel` function would add that column's values to the generated Target entity's attributes.  It would appear as:

```
{
"attributes":{
  "name": "SomeName"
  "qualifiedName": "SomeQualifiedName",
  "data-type": "Value-from-cell"
  }
}
```


## Schema of Columns and Tables

When using the `from_excel` function, the order of columns or sheets does not matter.

```
COLUMNS SHEET [
    "Target Table", "Target Column", "Target Classifications",
    "Source Table", "Source Column", "Source Classifications",
    "Transformation"
]

TABLES SHEET [
    "Target Table", "Target Type", "Target Classifications",
    "Source Table", "Source Type", "Source Classifications",
    "Process Name", "Process Type"
]
ENTITYDEF_TEMPLATE = [
    "Entity TypeName", "name", "description",
    "isOptional", "isUnique", "defaultValue",
    "typeName", "displayName", "valuesMinCount",
    "valuesMaxCount", "cardinality", "includeInNotification",
    "indexType", "isIndexable"
]
```


# Reading the Excel using `from_excel`

The `from_excel` function facilitates creating column level lineage entities.

See an end-to-end sample at [samples/sample_excel.py](https://github.com/wjohnson/pyapacheatlas/blob/master/samples/end_to_end_excel_sample.py).

The example below demonstrates creating the template file, assuming it has been populated, reads in that file, and then prints the generated atlas entities.

```
import json

# PyApacheAtlas packages
from pyapacheatlas.scaffolding import column_lineage_scaffold # Create dummy types
from pyapacheatlas.scaffolding.templates import excel_template # Create the excel template file to be populated
from pyapacheatlas.readers import from_excel # Read in the populated excel file.
from pyapacheatlas.readers.excel import ExcelConfiguration # Customize header prefixes (e.g. "Sink" rather than "Target") and sheet names

if __name__ == "__main__":

    # Create an empty excel template to be populated
    file_path = "./atlas_excel_template.xlsx"
    excel_template(file_path)

    # Populate the excel template manually.

    # Generate the base atlas type defs for the demo of table and column lineage
    atlas_type_defs = column_lineage_scaffold("demo", useColumnMapping=True)
    # Alternatively, you can get all atlas types via...
    # all_type_defs = client.get_all_typedefs()

    # Instantiate some required objects and generate the atlas entities!
    excel_config = ExcelConfiguration()
    excel_results = from_excel(file_path, excel_config, atlas_type_defs, use_column_mapping=True)
    print(json.dumps(excel_results ,indent=2))

    # Be sure to clean up the excel file stored in file_path
```

## Reading the entity definitions with `excel_typeDefs`

The `excel_typeDefs` function provides a way to read in the EntityDefs sheet and build one or many entity type definitions.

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
* entity_source_prefix:Defaults to "Source" and represents the prefix of the columns in Excel to be considered related to the source table or column.
* entity_target_prefix: Defaults to "Target" and represents the prefix of the columns in Excel to be considered related to the target table or column.
* entity_process_prefix: Defaults to "Process" and represents the prefix of the columns in Excel to be considered related to the table process.
* column_transformation_name: Defaults to "Transformation" and identifies the column that represents the transformation for a specific column.

However, the suffixes for the required columns cannot be changed.  See [Schema of Columns and Tables](#schema-of-columns-and-tables).