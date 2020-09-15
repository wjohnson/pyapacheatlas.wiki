## readers.lineagemixin

### parse_table_lineage / parse_column_lineage
* If a table or column is mentioned multiple times in `json_rows`, the later attributes will supersede the earlier attributes.

## readers.excel.ExcelReader / readers.reader.Reader

### parse_lineages
* Does not support multiple outputs from same process.

### parse_bulk_entities
* If you plan on using a relationship attribute, you must define the related entity prior to referencing it in the (Relationship) field.
  * For example, a table entity must be declared before a column entity uses it and references it in the (Relationship) table column.