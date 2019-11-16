# 1.0.0 => 1.1.0

* BulkId references will now be resolved within bulk-operations
* Fix error messages on bulk-endpoint that claimed the used http method was PUT instead of PATCH
* fixed erroneous handling of patch filter-requests for complex types that did not have any match (the resource remained unchanged but RFC7644 demands a bad request with a scimType of noTarget)
* the resourceType attribute in the meta-attribute is now also added to meta on the list-resources endpoint
* Moved Address class into package for multiValued types and changed its type to multiValued
* added feature autoSorting
* added feature singletonEndpoint
* ResourceHandler method list received additional parameters (attributes and excludedAttributes)
* patch will no longer call the update method if no effective changes have been made