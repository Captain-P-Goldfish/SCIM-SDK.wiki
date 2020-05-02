You need five things to start with the server implementation.

1. a JSON "Resource Type" definition
2. a JSON "Resource Schema" definition
3. a "ServiceProvider" configuration
4. a "ResourceNode" implementation that is a java object that represents the "Resource Schema"
5. a "ResourceHandler" implementation to handle your "ResourceNode"

First of all lets start with a simple "Resource Type" definition:

#### Resource Type

With a resource type definition you add a new endpoint to your application. Each resource type is bound to a "Resource Schema" definition that describes the JSON structure handled by that endpoint.

Lets say you got an application that must handle keystores for some reason. An appropriate "Resource Type" definition might look like this:
```json
    {
      "schemas": [
        "urn:ietf:params:scim:schemas:core:2.0:ResourceType"
      ],
      "id": "Keystore",
      "name": "Keystore",
      "description": "handles the companies keystores",
      "schema": "urn:custom:params:scim:schemas:mycompany:2.0:Keystore",
      "endpoint": "/Keystores",
      "meta": {
        "resourceType": "ResourceType",
        "created": "2020-05-02T14:51:11+02:00",
        "lastModified": "2020-05-02T14:51:11+02:00",
        "location": "/ResourceTypes/Keystore"
      }
    }
```

The meta attribute here is optional and may be omitted but the other fields should be set.

1. The fields "id" and "name" are basically the same and should contain the same value.
2. the field "description" is just a human readable explanation of what the endpoint does
3. the field "schema" references the "Resource Schema" definitions "id" field (will be explained next)
4. the field "endpoint" defines the context path of the URL to access the endpoints of this resource type

Thats all to step 1. You just defined an endpoint.



#### Resource Schema

A resource schema defines how the json structure that is accepted by your endpoint looks like. If a client sends other attributes that are not defined by this schema the application will filter these attributes and remove them from the structure before you get your resource object.

To define a "Resource Schema" we will define a schema that is usable by our previous defined "Resource Type":

```json
{
  "schemas": [
    "urn:ietf:params:scim:schemas:core:2.0:Schema"
  ],
  "id": "urn:custom:params:scim:schemas:mycompany:2.0:Keystore",
  "name": "Keystore",
  "description": "the data of a keystore handled by the company",
  "attributes": [
    {
      "name": "id",
      "type": "string",
      "description": "Unique identifier for the SCIM Resource as defined by the Service Provider.",
      "mutability": "readOnly",
      "returned": "always",
      "uniqueness": "server",
      "multiValued": false,
      "required": true,
      "caseExact": true
    },
    {
      "name": "name",
      "type": "string",
      "description": "a filename or a human readable identifier that describes what this keystore is for.",
      "mutability": "readWrite",
      "returned": "default",
      "uniqueness": "none",
      "multiValued": false,
      "required": false,
      "caseExact": true
    },
    {
      "name": "keystorePassword",
      "type": "string",
      "description": "the password of a keystore.",
      "mutability": "writeOnly",
      "returned": "never",
      "uniqueness": "none",
      "multiValued": false,
      "required": true,
      "caseExact": true
    },
    {
      "name": "keystoreType",
      "type": "string",
      "canonicalValues": [
        "JKS",
        "JCEKS",
        "PKCS12"
      ],
      "description": "the type of the keystore that is important to parse it.",
      "mutability": "readWrtie",
      "returned": "default",
      "uniqueness": "none",
      "multiValued": false,
      "required": true,
      "caseExact": false
    },
    {
      "name": "entries",
      "type": "complex",
      "description": "Describes the contained entries within the keystore",
      "mutability": "readWrite",
      "returned": "default",
      "uniqueness": "none",
      "multiValued": true,
      "required": true,
      "caseExact": false,
      "subAttributes": [
        {
          "name": "alias",
          "type": "string",
          "description": "the alias of an entry",
          "mutability": "readWrite",
          "returned": "always",
          "uniqueness": "none",
          "multiValued": false,
          "required": true,
          "caseExact": true
        },
        {
          "name": "keyPassword",
          "type": "string",
          "description": "the password to access the secret key on this entry",
          "mutability": "writeOnly",
          "returned": "never",
          "uniqueness": "none",
          "multiValued": false,
          "required": true,
          "caseExact": true
        },
        {
          "name": "certificateChain",
          "type": "string",
          "description": "a base64 encoded certificate array in UTF-8 encoding. The chain should be resolved from index 0 to last-index to get its correct order",
          "mutability": "readWrite",
          "returned": "default",
          "uniqueness": "none",
          "multiValued": true,
          "required": true,
          "caseExact": true
        },
        {
          "name": "privateKey",
          "type": "string",
          "description": "the private key of this entry. Should be a base64 encoded string encoded in UTF-8",
          "mutability": "writeOnly",
          "returned": "never",
          "uniqueness": "none",
          "multiValued": false,
          "required": false,
          "caseExact": true
        }
      ]
    }
  ],
  "meta": {
    "resourceType": "Schema",
    "created": "2020-05-02T14:51:11+02:00",
    "lastModified": "2020-05-02T14:51:11+02:00",
    "location": "/ResourceTypes/Keystore"
  }
}
```

Alright there is a lot to see in the schema structure but this is actually pretty simple and will be explained in the following:

1. the field "id" is the "Resource Schema"s identifier. You will find this value also in the "Resource Type" definition under the field "schema". This is how you link these two files.
2. the field "name" should contain a direct identifier that is human readable.
3. the field "description" is a simple human readable description of the schema
4. the "attributes" field is an array that contains the field-definitions of how your json document should look like. These attributes are eventually validated in the request that they are matching the defined requirements.

Now explaining the attributes:

1. The "id" attribute is a required attribute and MUST be defined for each schema. The type does not matter but it is per default defined as string.
2. The "name" attribute is an optional attribute that might be used as a filename or something similiar
3. the "keystorePassword" attribute holds the password to access the keystore
   * the "mutability" field is set to "writeOnly"
   * the "returned" field is set to "never"
     * the mutability "writeOnly" must always go along with returned value "never"
   * Even if you put the keystorePassword accidentially into your response the scim-sdk will notice this and remove this attribute from the response.
4. the "keystoreType" attribute is an enum. The predefined values are identified by the field "canonicalValues"
5. the "entries" attribute is a multivalued complex type with several sub-attributes
   1. the "alias" attribute defines the name of an alias within the keystore
   2. the "keyPassword" attribute is again a "writeOnly" string representation
   3. the "certificateChain" attribute is a multivalued string attribute that contains the whole chain of the given alias from the keystore
   4. the "privateKey" attribute is the secret key from the given alias in the keystore and is again a "writeOnly" attribute

That's it you defined an endpoint and the schema representation that is handled by that endpoint.

#### provide a "ServiceProvider" configuration

This is very simple just create an instance of `ServiceProvider`as follows:

```java
import de.captaingoldfish.scim.sdk.common.resources.ServiceProvider;
import de.captaingoldfish.scim.sdk.common.resources.multicomplex.AuthenticationScheme;
...
public ServiceProvider getServiceProviderConfig()
  {
    AuthenticationScheme authScheme = AuthenticationScheme.builder()
                                                          .name("OAuth Bearer Token")
                                                          .description("Authentication scheme using the OAuth "
                                                                       + "Bearer Token Standard")
                                                          .specUri("http://www.rfc-editor.org/info/rfc6750")
                                                          .type("oauthbearertoken")
                                                          .build();
    return ServiceProvider.builder()
                          .filterConfig(FilterConfig.builder().supported(true).maxResults(50).build())
                          .sortConfig(SortConfig.builder().supported(true).build())
                          .changePasswordConfig(ChangePasswordConfig.builder().supported(true).build())
                          .bulkConfig(BulkConfig.builder().supported(true).maxOperations(10).build())
                          .patchConfig(PatchConfig.builder().supported(true).build())
                          .authenticationSchemes(Collections.singletonList(authScheme))
                          .eTagConfig(ETagConfig.builder().supported(true).build())
                          .build();
  }
```

The "ServiceProvider" configuration can be changed during runtime and the changes will take effect immedtiately.

1. *_AuthenticationScheme_*: A required object that must be added to the "ServiceProvider" configuration. Eventhough it will have no effects on the application you must describe the authentication methods that may be used to access your scim application.
2. *_FilterConfig_*: if support is set to false the handler implementation will get only "null" values on the method parameter "FilterNode" even if the client has set a filter. (Note that also the auto-filtering feature will not work even if you have set the support for auto-filtering to true. The "ServiceProvider" configuration takes precedence)
3. *_SortConfig_*:  if support is set to false the handler implementation will get only "null" values on the method parameters "sortBy" and "sortOrder" even if the client send them along. (Note that also the auto-sorting feature will not work even if you have set the support for auto-sorting to true. The "ServiceProvider" configuration takes precedence)
4. *_ChangePasswordConfig_*: The api does ignore this configuration. This is something you must handle on your own because there is no concrete or reliable way in which the api might give support for this feature
5. *_BulkConfig_*: if set to false requests to the BulkEndpoint will cause a status of 501 (NotImplemented)
6. *_PatchConfig_*: if set to false requests to the PatchEndpoint will cause a status of 501 (NotImplemented)
7. *_ETagConfig_*: if set to _true_ you should provide a version to each resource within the "meta" attribute. If you do not set the version field the api will calculate an SHA-1 hash on all resources that do not contain a version and fill the version-attribute with the hash value.


#### provide a "ResourceNode" implementation

The "ResourceNode" is basically your DTO (data transfer object) implementation. The "ResourceNode" is a jackson "_ObjectNode_" extension and should provide methods you can use to directly access the fields within your JSON structure: 

```java
TODO
```