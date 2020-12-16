This is a collection of "tips" for working with Azure Purview types.


# Resource Set and Tabular Schema

The Schema of a Resource Set is actually a *tabular_scheam* entity that contains zero or more *column* entities.
* Resource Set has a "tabular_schema" relationship attribute that must be a tabular_schema entity.
* Column has a "composeSchema" relationship attribute that is REQUIRED and must be a "tabular_schema" entity.

```
+--------+      +-------+     +------+
|Resource|      |Tabular|     |Column|
|   Set  +----->+Schema +---->+      |
+--------+      +-------+     +------+
   "tabular_schema"   "composeSchema"  
```

## Create your own Resource Set

```python
import json
import os

from pyapacheatlas.auth import ServicePrincipalAuthentication
from pyapacheatlas.core import AtlasClient, AtlasEntity, TypeCategory
from pyapacheatlas.readers import ExcelConfiguration, ExcelReader

if __name__ == "__main__":
    oauth = ServicePrincipalAuthentication() # See samples for instantiation
    atlas_client = AtlasClient() # See samples for instantiation
    
    # Create a Tabular Schema entity
    ts = AtlasEntity(
        name="demotabschema",
        typeName="tabular_schema",
        qualified_name="pyapache://demotabschema",
        guid = -2
    )
    # Create a Column entity that references your tabular schema
    col01 = AtlasEntity(
        name="democolumn",
        typeName="column",
        qualified_name="pyapche://mycolumn",
        guid=-3,
        attributes={
            "type":"Blah",
            "description": "blabh blah"
        },
        relationshipAttributes = {
            "composeSchema": ts.to_json(minimum=True)
        }
    )

    # Create a resource set that references the tabular schema
    rs = AtlasEntity(
        name="demoresourceset",
        typeName="azure_datalake_gen2_resource_set",
        qualified_name="pyapache://demors",
        guid = -1,
        relationshipAttributes = {
            "tabular_schema": ts.to_json(minimum=True)
        }
    )

    # Upload entities
    results = atlas_client.upload_entities(
        [rs.to_json(), ts.to_json(), col01.to_json()]
    )
    # Print out results to see the guid assignemnts
    print(json.dumps(results, indent=2))
```

## Update an Existing Column
```python
# Omitting imports as seen in the previous step
    ts = AtlasEntity(
        name="demotabschema",
        typeName="tabular_schema",
        qualified_name="pyapache://demotabschema",
        guid = -1
    )

    updated_col01 = AtlasEntity(
        name="democolumn",
        typeName="column",
        qualified_name="pyapche://mycolumn",
        guid=-2,
        attributes={
            "type":"Blah2",
            "description": "blabh2 blah23"
        },
        relationshipAttributes = {
            "composeSchema":  ts.to_json(minimum=True)
            # Alternatively, if you know the guid, your reference is simpler
            # And you don't need to upload / instantiate a "dummy" of your existing tabular_schema.
            # You can also get an entity by name using atlas_client.get_entity method
            # ts_guid = atlas_client.get_entity(qualifiedName="pyapache://demotabschema", typeName="tabular_schema")
            #"composeSchema": {"guid": "cdd919a0-your-guid-a896-18f6f6f60000"}
        }
    )

    # When updating the column, you need the tabular schema entity ONLY if you are using the "header"
    # method (AtlasEntity.to_json(minimum=True)). If you are using the guid in the column's composeSchema
    # you don't need to upload the tabular schema object.
    results = atlas_client.upload_entities( [updated_col01.to_json(), ts.to_json() ] )

    print(json.dumps(results, indent=2))
```
