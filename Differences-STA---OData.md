Things that are different between OData and the SensorThings API
* `@iot.selfLink` == `@id`  
  These IDs in OData can be Dereferenceable, but don't have to be. If they are this can be annotated with [DereferenceableIDs](https://github.com/oasis-tcs/odata-vocabularies/blob/main/vocabularies/Org.OData.Core.V1.md#DereferenceableIDs).
  These IDs can follow OData standard URL patterns. If they do, this can be annotated with [ConventionalIDs](https://github.com/oasis-tcs/odata-vocabularies/blob/main/vocabularies/Org.OData.Core.V1.md#ConventionalIDs).
* `@iot.id` is a normal field (usually `id`)  
  The SensorThings API uses the name `@iot.id` for the primary key field. Even though this name starts with an `@`, this has no special meaning.
* `@iot.navigationLink` == `@navigationLink`  
  The semantics are the same.

Things that are missing from the SensorThings API
* Metadata document
* `@context` in every json response, linking to the $metadata document
* `metadata=none|minimal|full`: [Controlling the Amount of Control Information in Responses](https://docs.oasis-open.org/odata/odata-json-format/v4.01/odata-json-format-v4.01.html#_Toc38457725)
* Multi-field primary keys (ids)
* Removing references: [AddressingReferencesbetweenEntities](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part2-url-conventions.html#sec_AddressingReferencesbetweenEntities) [RemoveaReferencetoanEntity](https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html#sec_RemoveaReferencetoanEntity)

| STA | OData 4.0 | OData 4.01 |
| --- | --- | --- |
| `@iot.selfLink` | `@odata.id` | `@id` |
| `@iot.navigationLink` | `@odata.navigationLink` | `@navigationLink` |
| `@iot.id` | `id` (@ and . confuse clients) | `id` (@ and . confuse clients) |
| | `@odata.context` | `@context` |
| property type ANY | not supported | Edm.Untyped |