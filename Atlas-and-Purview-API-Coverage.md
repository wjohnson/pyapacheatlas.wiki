# Apache Atlas API Coverage

[Latest Atlas API Doc](http://atlas.apache.org/api/v2/index.html)

The below table shows which API endpoints are implemented in the PyApacheAtlas package. Where it references AtlasClient, it is also implemented for the PurviewClient as well.

|Name|Path|Method|Pyapacheatlas Support|
|----|----|----|----|
|DiscoveryREST| All | Any |:x:|
|EntityREST|/v2/entity|POST|:heavy_check_mark: AtlasClient.upload_entities|
|EntityREST|/v2/entity/bulk|DELETE|:heavy_check_mark: AtlasClient.delete_entity|
|EntityREST|/v2/entity/bulk|GET|:heavy_check_mark: AtlasClient.get_entity|
|EntityREST|/v2/entity/bulk|POST|:heavy_check_mark: AtlasClient.upload_entities|
|EntityREST|/v2/entity/bulk/classification|POST|:heavy_check_mark: AtlasClient.classify_bulk_entities|
|EntityREST|/v2/entity/bulk/headers|GET|:x:|
|EntityREST|/v2/entity/bulk/setClassifications|POST|:x:|
|EntityREST|/v2/entity/businessmetadata/import|POST|:x:|
|EntityREST|/v2/entity/guid/{guid}|DELETE|:heavy_check_mark: AtlasClient.delete_entity|
|EntityREST|/v2/entity/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_entity|
|EntityREST|/v2/entity/guid/{guid}|PUT|:heavy_check_mark: AtlasClient.upload_entities|
|EntityREST|/v2/entity/{guid}/audit|GET|:x:|
|EntityREST|/v2/entity/businessmetadata/import/template|GET|:x:|
|EntityREST|/v2/entity/guid/{guid}/businessmetadata|DELETE|:x:|
|EntityREST|/v2/entity/guid/{guid}/businessmetadata|POST|:x:|
|EntityREST|/v2/entity/guid/{guid}/classifications|GET|:heavy_check_mark: AtlasClient.get_entity_classifications|
|EntityREST|/v2/entity/guid/{guid}/classifications|POST|:heavy_check_mark: AtlasClient.classify_entity|
|EntityREST|/v2/entity/guid/{guid}/classifications|PUT|:heavy_check_mark: AtlasClient.classify_entity|
|EntityREST|/v2/entity/guid/{guid}/header|GET|:heavy_check_mark: AtlasClient.get_entity_header|
|EntityREST|/v2/entity/guid/{guid}/labels|DELETE|:x:|
|EntityREST|/v2/entity/guid/{guid}/labels|POST|:x:|
|EntityREST|/v2/entity/guid/{guid}/labels|PUT|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}|DELETE|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}|POST|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}|PUT|:x:|
|EntityREST|/v2/entity/bulk/uniqueAttribute/type/{typeName}|DELETE|:x:|
|EntityREST|/v2/entity/bulk/uniqueAttribute/type/{typeName}|GET|:white_check_mark: Privately used in AtlasClient.get_entity|
|EntityREST|/v2/entity/bulk/uniqueAttribute/type/{typeName}|PUT|:x:|
|EntityREST|/v2/entity/guid/{guid}/businessmetadata/{bmName}|GET|:x:|
|EntityREST|/v2/entity/guid/{guid}/classification/{classificationName}|DELETE|:heavy_check_mark: AtlasClient.declassify_entity|
|EntityREST|/v2/entity/guid/{guid}/classification/{classificationName}|GET|:heavy_check_mark: AtlasClient.get_entity_classifications|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/classifications|POST|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/classifications|PUT|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/header|GET|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/labels|DELETE|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/labels|POST|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/labels|PUT|:x:|
|EntityREST|/v2/entity/uniqueAttribute/type/{typeName}/classification/{classificationName}|DELETE|:x:|
|GlossaryREST|/v2/glossary|GET|:heavy_check_mark: AtlasClient.get_glossary|
|GlossaryREST|/v2/glossary|POST|:x:|
|GlossaryREST|/v2/glossary/categories|POST|:x:|
|GlossaryREST|/v2/glossary/category|POST|:x:|
|GlossaryREST|/v2/glossary/import|POST|:x:|
|GlossaryREST|/v2/glossary/term|POST|:heavy_check_mark: AtlasClient.upload_terms|
|GlossaryREST|/v2/glossary/terms|POST|:heavy_check_mark: AtlasClient.upload_terms|
|GlossaryREST|/v2/glossary/{glossaryGuid}|DELETE|:x:|
|GlossaryREST|/v2/glossary/{glossaryGuid}|GET|:heavy_check_mark: AtlasClient.get_glossary|
|GlossaryREST|/v2/glossary/{glossaryGuid}|PUT|:x:|
|GlossaryREST|/v2/glossary/category/{categoryGuid}|DELETE|:x:|
|GlossaryREST|/v2/glossary/category/{categoryGuid}|GET|:x:|
|GlossaryREST|/v2/glossary/category/{categoryGuid}|PUT|:x:|
|GlossaryREST|/v2/glossary/import/template|GET|:x:|
|GlossaryREST|/v2/glossary/term/{termGuid}|DELETE|:x:|
|GlossaryREST|/v2/glossary/term/{termGuid}|GET|:heavy_check_mark: AtlasClient.get_glossary_term|
|GlossaryREST|/v2/glossary/term/{termGuid}|PUT|:x:|
|GlossaryREST|/v2/glossary/{glossaryGuid}/categories|GET|:x:|
|GlossaryREST|/v2/glossary/{glossaryGuid}/detailed|GET|:heavy_check_mark: AtlasClient.get_glossary|
|GlossaryREST|/v2/glossary/{glossaryGuid}/partial|PUT|:x:|
|GlossaryREST|/v2/glossary/{glossaryGuid}/terms|GET|:x:|
|GlossaryREST|/v2/glossary/category/{categoryGuid}/partial|PUT|:x:|
|GlossaryREST|/v2/glossary/category/{categoryGuid}/related|GET|:x:|
|GlossaryREST|/v2/glossary/category/{categoryGuid}/terms|GET|:x:|
|GlossaryREST|/v2/glossary/term/{termGuid}/partial|PUT|:x:|
|GlossaryREST|/v2/glossary/terms/{termGuid}/assignedEntities|DELETE|:x:|
|GlossaryREST|/v2/glossary/terms/{termGuid}/assignedEntities|GET|:x:|
|GlossaryREST|/v2/glossary/terms/{termGuid}/assignedEntities|POST|:x:|
|GlossaryREST|/v2/glossary/terms/{termGuid}/assignedEntities|PUT|:x:|
|GlossaryREST|/v2/glossary/terms/{termGuid}/related|GET|:x:|
|GlossaryREST|/v2/glossary/{glossaryGuid}/categories/headers|GET|:x:|
|GlossaryREST|/v2/glossary/{glossaryGuid}/terms/headers|GET|:x:|
|LineageREST|/v2/lineage/{guid}|GET|:x:|
|LineageREST|/v2/lineage/uniqueAttribute/type/{typeName}|GET|:x:|
|RelationshipREST|/v2/relationship|POST|:heavy_check_mark: AtlasClient.upload_relationship|
|RelationshipREST|/v2/relationship|PUT|:x:|
|RelationshipREST|/v2/relationship/guid/{guid}|DELETE|:x:|
|RelationshipREST|/v2/relationship/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_relationship|
|TypesREST|/v2/types/typedefs|DELETE|:x:|
|TypesREST|/v2/types/typedefs|GET|:heavy_check_mark: AtlasClient.get_all_typedefs|
|TypesREST|/v2/types/typedefs|POST|:heavy_check_mark: AtlasClient.upload_typedefs|
|TypesREST|/v2/types/typedefs|PUT|:heavy_check_mark: AtlasClient.upload_typedefs|
|TypesREST|/v2/types/typedefs/headers|GET|:heavy_check_mark: AtlasClient._get_typedefs_header|
|TypesREST|/v2/types/businessmetadatadef/guid/{guid}|GET|:x:|
|TypesREST|/v2/types/businessmetadatadef/name/{name}|GET|:x:|
|TypesREST|/v2/types/classificationdef/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.CLASSIFICATION, guid=)|
|TypesREST|/v2/types/classificationdef/name/{name}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.CLASSIFICATION, guid=)|
|TypesREST|/v2/types/entitydef/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.ENTITY, guid=)|
|TypesREST|/v2/types/entitydef/name/{name}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.ENTITY, name=)|
|TypesREST|/v2/types/enumdef/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.ENUM, guid=)|
|TypesREST|/v2/types/enumdef/name/{name}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.ENUM, name=)|
|TypesREST|/v2/types/relationshipdef/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.RELATIONSHIP, guid=)|
|TypesREST|/v2/types/relationshipdef/name/{name}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.RELATIONSHIP, name=)|
|TypesREST|/v2/types/structdef/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.STRUCT, guid=)|
|TypesREST|/v2/types/structdef/name/{name}|GET|:heavy_check_mark: AtlasClient.get_typedef(TypeCategory.STRUCT, name=)|
|TypesREST|/v2/types/typedef/guid/{guid}|GET|:heavy_check_mark: AtlasClient.get_typedef|
|TypesREST|/v2/types/typedef/name/{name}|GET|:heavy_check_mark: AtlasClient.get_typedef|
|TypesREST|/v2/types/typedef/name/{typeName}|DELETE|:heavy_check_mark: AtlasClient.delete_type|

