## How Patch is handled:

Patch was implemented as defined in RFC7644 section 3.5.2 but some parts of patch were not described or just vague which is why this page shall demonstrate how patch within this implementation is handled.

---
**NOTE:**

In case that a **_patch_**-operation is executed the update method is eventually called with the patched resource.

---

In case that the client uses either the **_add_** or the **_replace_** operation and omits the **_path_** attribute only a single value is allowed which must be a complex json node that describes the resource itself. In this case there are only a few differences between **_add_** and **_replace_**:

* In case of simple attributes as "userName" or "locale" there is no difference between **_add_** and **_replace_**
* In case of simple array types the both operations do exactly what you would expect:
  * **_add_**: adds the given values to the array
  * **_replace_**: replaces the whole array with the values in the patch operation
* In case of complex types e.g. "name":
  * **_add_**: adds the single inner simple attributes from the given value into the already existing complex node.
  * **_replace_**: replaces the whole complex node
* In case of multi valued complex types e.g. "emails":
  * **_add_**: adds the given complex nodes to the emails-array
  * **_replace_**: replaces the whole array with the given email-representations


But the more interesting part is if a **_path_**-attribute has been given. This has been seperated into two cases
 1. simple **_path_** values e.g.: "userName" or "name.givenName" or "emails.value"
 2. filter **_path_** values e.g.: "name[givenName eq "Norris"].familyName or "emails[displayName sw "Kn"]"

We will start with the first case:
### simple _path_ values
The short description is that this case behaves almost exactly as the way without a path attribute. The difference here is that dependent on the target type several values are allowed or not

---

imagine the following request
```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "userName",
    "op" : "add",
    "value" : [ "chuck" ]
  } ]
}
```
#### **add**, **replace**:
* "userName" present
   * the attribute is replaced
* "userName" **not** present
   * the attribute is added

---

```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "name",
    "op" : "add",
    "value" : [ "{\"givenName\": \"Carlos\", \"familyName\": \"Norris\"}" ]
  } ]
}
```
#### **add**:
* "name" present
  * the values "givenName" and "familyName" are added to the existing name-attribute
* "name" **not** present
  * the name attribute is added with the two values "givenName" and "familyName"

#### **replace**
* "name" present
  * the whole name attribute is replaced so that only a name attribute with the values "givenName" and "familyName" remains
* "name" **not** present
  * the name attribute is added with the two values "givenName" and "familyName"


---

```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "name.givenName",
    "op" : "add",
    "value" : [ "Carlos" ]
  } ]
}
```
#### **add**, **replace**:
* "name" **not** present
   * the attribute name is created
* "name.givenName" present
   * the attribute is replaced
* "name.givenName" **not** present
   * the attribute is added

---

```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "emails",
    "op" : "add",
    "value" : [ "{\"value\": \"chuck@norris.com\", \"type\": \"work\"}", 
                "{\"value\": \"for_home@norris.com\", \"type\": \"home\"}" ]
  } ]
}
```
#### **add**
* "emails" present
  * two new complex email-nodes are added to the "emails"-attribute array
* "emails" **not** present
  * the emails attribute is created and the new email-nodes are added to it

#### **replace**
* "emails" present
  * the whole emails-array is exchanged for the given two new email-nodes
* "emails" **not** present
  * the emails attribute is created and the new email-nodes are added to it

---

```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "emails.type",
    "op" : "add",
    "value" : [ "work" ]
  } ]
}
```
#### **add**, **replace**:
* "emails" **not** present
  * a bad request is returned because no email nodes are present in the "emails" attribute
* "emails.type" present
  * the attribute is replaced within **each existing** email-node
* "emails.type" **not** present
  * the attribute is added within **each existing** email-node

---

In the standard resources defined in RFC7643 "User" and "Group" you will not find any declarations of simple-arrays. But imagine the following patch operation
```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "multivalued.stringarray",
    "op" : "add",
    "value" : [ "hello", "world" ]
  } ]
}
```
#### **add**:
* "multivalued" **not** present
  * a bad request is returned because there are no complex nodes to which an attribute could be added
* "multivalued.stringarray" present
  * the values "hello" and "world" are added to **each existing** "multivalued.stringarray"-node
* "multivalued.stringarray" **not** present
  * a new "stringarray" attribute is created in **each existing** "multivalued"-node with the values "hello" and "world"

#### **replace**:
* "multivalued" **not** present
  * a bad request is returned because there are no complex nodes on which an attribute could be replaced
* "multivalued.stringarray" present
  * the "stringarray" attributes of **each existing** "multivalued"-node is replaced with a new array containing the two values "hello" and "world"
* "multivalued.stringarray" **not** present
  * a new "stringarray" attribute containing the two values "hello" and "world" is created for **each existing** "multivalued"-node

---

this have been the easy patch operations. Now we are coming to the more complex operations with filter-expressions

```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "userName[type eq "work"]",
    "op" : "add",
    "value" : [ "chuck" ]
  } ]
}
```
* throws simply a bad request because its an invalid filter. The attribute "userName" is a simple attribute and therefore an attribute with the scheme "userName.type" does not exist

---
 
```json
{
  "schemas" : [ "urn:ietf:params:scim:api:messages:2.0:PatchOp" ],
  "Operations" : [ {
    "path" : "name[givenName eq "work"].familyName",
    "op" : "add",
    "value" : [ "chuck" ]
  } ]
}
```
#### **add**, **replace**
* "name" **not** present
  * nothing happens resource remains unchanged
* "name.givenName" **not** present
  * nothing happens resource remains unchanged
* "name.givenName" present and filter matches
  * the attribute "familyName" is added to the name-attribute
* "name.givenName" present and filter does **not** match
  * nothing happens resource remains unchanged
