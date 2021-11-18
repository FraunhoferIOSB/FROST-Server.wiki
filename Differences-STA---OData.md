Things that are different between OData and the SensorThings API
* `@iot.selfLink` == `@id`
* `@iot.id` is a normal field (usually `id`)
* `@iot.navigationLink` == `@navigationLink`

Things that are missing from the SensorThings API
* Metadata document
* Multi-field primary keys (ids)
* Removing references:
  https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part2-url-conventions.html#sec_AddressingReferencesbetweenEntities
  https://docs.oasis-open.org/odata/odata/v4.01/odata-v4.01-part1-protocol.html#sec_RemoveaReferencetoanEntity
