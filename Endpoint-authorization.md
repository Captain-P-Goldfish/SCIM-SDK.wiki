_@available since 1.2.0_

This page will explain how authorization is hanlded on endpoints for specific resource types.

First of all you can set authorization roles directly within the resource type definition. This is useful if you know the required roles for accessing the endpoints in advance. Alternatively you may set the necessary roles within the `ResourceType` instances.

#### Example
```json
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:ResourceType"
  ],
  "id": "User",
  "name": "User",
  "description": "User Account",
  "schema": "urn:ietf:params:scim:schemas:core:2.0:User",
  "endpoint": "/Users",
  "schemaExtensions": [
    {
      "schema": "urn:ietf:params:scim:schemas:extension:enterprise:2.0:User",
      "required": false
    }
  ],
  "urn:gold:params:scim:schemas:extension:url:2.0:ResourceTypeFeatures": {
    "authorization": {
      "roles": [
        "admin"
      ],
      "rolesCreate": [
        "create"
      ],
      "rolesGet": [
        "get"
      ],
      "rolesUpdate": [
        "update"
      ],
      "rolesDelete": [
        "delete"
      ]
    }
  }
}
```

What exactly does this example tell us?

* `roles`: required roles for all endpoints on the resource type.
* `rolesCreate`: required roles for the create endpoint. This attribute overrides the attribute `roles` for the create endpoint. The roles set in the `roles` attribute are completely ignored.
* `rolesGet`: required roles for the get and list endpoint. This attribute overrides the attribute `roles` for the get and list endpoint. The roles set in the `roles` attribute are completely ignored.
* `rolesUpdate`: required roles for the update and patch endpoint. This attribute overrides the attribute `roles` for the update and patch endpoint. The roles set in the `roles` attribute are completely ignored.
* `rolesDelete`: required roles for the delete endpoint. This attribute overrides the attribute `roles` for the delete endpoint. The roles set in the `roles` attribute are completely ignored.
