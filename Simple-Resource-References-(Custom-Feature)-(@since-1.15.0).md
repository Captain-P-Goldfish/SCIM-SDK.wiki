With version 1.15.0 it will be possible to define simple resource-reference fields. Up until version 1.14 it was necessary to declare a complex type to utilize this feature. An example is the `members`-attribute of the Group schema.

```json
{
      "name": "members",
      "type": "complex",
      "description": "A list of members of the Group.",
      "mutability": "readWrite",
      "returned": "default",
      "uniqueness": "none",
      "multiValued": true,
      "required": false,
      "caseExact": false,
      "subAttributes": [
        {
          "name": "value",
          "type": "string",
          "description": "Identifier of the member of this Group.",
          "mutability": "immutable",
          "returned": "default",
          "uniqueness": "none",
          "multiValued": false,
          "required": true,
          "caseExact": false
        },
        {
          "name": "$ref",
          "type": "reference",
          "description": "The uri corresponding to a SCIM resource that is a member of this Group.",
          "mutability": "immutable",
          "returned": "default",
          "uniqueness": "none",
          "multiValued": false,
          "required": false,
          "caseExact": false,
          "referenceTypes": [
            "resource"
          ]
        },
        {
          "name": "display",
          "type": "string",
          "description": "A human-readable name for the Member",
          "mutability": "readWrite",
          "returned": "default",
          "uniqueness": "none",
          "multiValued": false,
          "required": false,
          "caseExact": false
        },
        {
          "name": "type",
          "type": "string",
          "description": "A label indicating the type of resource, e.g. 'User' or 'Group'",
          "mutability": "readWrite",
          "returned": "default",
          "uniqueness": "none",
          "multiValued": false,
          "required": false,
          "caseExact": false
        }
      ]
    }
```

essential to a resource reference was that the complex parent type contains a `value`-attribute and a `$ref`-attribute that is of type `reference` and has the `referenceType=resource`.

With version 1.15.0 it is possible to define a resource reference flat in a single attribute that is not dependent of a complex parent attribute:

```json
{
    "name": "userId",
    "type": "reference",
    "referenceTypes": [
        "resource"
    ],
    "resourceType": "User",
    "description": "a simple user reference.",
    "mutability": "readWrite",
    "returned": "default",
    "uniqueness": "none",
    "multiValued": false,
    "required": false,
    "caseExact": false
}
```

This attribute definition of `type` `reference` and it contains as one and only `referenceType` the value `resource`. In order to bind it to a specific resourceType so that the SCIM-SDK will acknowledge this attribute as resource reference it must contain the custom-attribute `resourceType` which is set to `User` in this example. The value of the `resourceType` attribute must point to an existing resource type. So it is not possible to register a new resource type with a resource reference that was not yet registered. Take this into account when registering your resource types.

Simple resource references are supported on all types of attributes: `simple`, `simple multivalued`, `complex` and `multivalued complex`.

## Resolvable with Bulk-Get feature

The flat resource references are resolvable by the Bulk-Get custom feature. See: https://github.com/Captain-P-Goldfish/SCIM-SDK/wiki/Bulk-Get-(Custom-Feature)-(@since-1.15.0)

## Using BulkId references on simple resource references

It is possible to use bulkId references within bulk requests. See: https://github.com/Captain-P-Goldfish/SCIM-SDK/wiki/BulkId-reference-resolving


