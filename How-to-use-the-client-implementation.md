Using the client implementation is pretty simple. Just perform the following steps

1. create a http client configuration with the "ScimClientConfig" object
2. create an instance of "ScimRequestBuilder"

in the following I will provide some exmaple on how to use the request builder:

```java
ScimClientConfig scimClientConfig = ScimClientConfig.builder()
                                                        .connectTimeout(5)
                                                        .requestTimeout(5)
                                                        .socketTimeout(5)
                                                        .clientAuth(getClientAuthKeystore())
                                                        .truststore(getTruststore())
                                                        // hostname verifier disabled for tests
                                                        .hostnameVerifier((s, sslSession) -> true)
                                                        .build();
final String scimApplicationBaseUrl = "https://localhost:8443/realm/master/scim/v2";
ScimRequestBuilder scimRequestBuilder = new ScimRequestBuilder(scimApplicationBaseUrl, scimClientConfig);
```

Like this you can create a request builder that should be able to handle each resource from the server.

---

### NOTE

The "ScimRequestBuilder" is an AutoCloseable. But you do not need to create a new instance after calling the close() method. The close()-method will simply close the current underlying apache-http-client instance and a new instance is provided as soon as you try to send a new request.

This is done to preserve Cookie-Authentication for as long as you need it. But you should close() the instance to make sure that you do not get any memory leaks.

---

#### Send a create request

```java
User user = User.builder().userName("goldfish").build();
String endpointPath = EndpointPaths.USERS; // holds the value "/Users"
ServerResponse<User> response = scimRequestBuilder.create(User.class, endpointPath)
                                                  .setResource(user)
                                                  .sendRequest();
if (response.isSuccess()) 
{
  User createdUser = response.getResource();
  // do something with it
}
else if(response.getErrorResponse() == null)
{
  // the response was not an error response as described in RFC7644
  String errorMessage = response.getResponseBody();
}
else
{
  ErrorResponse errorResponse = response.getErrorResponse();
  // do something with it
}
```

#### Send a get request

```java
String id = getIdOfExistingUser();
String endpointPath = EndpointPaths.USERS; // holds the value "/Users"
ServerResponse<User> response = scimRequestBuilder.get(User.class, endpointPath, id).sendRequest();
if (response.isSuccess()) 
{
  User returnedUser = response.getResource();
  // do something with it
}
else if(response.getErrorResponse() == null)
{
  // the response was not an error response as described in RFC7644
  String errorMessage = response.getResponseBody();
}
else
{
  ErrorResponse errorResponse = response.getErrorResponse();
  // do something with it
}
```

#### Send a list request

```java
String endpointPath = EndpointPaths.USERS; // holds the value "/Users"
ServerResponse<ListResponse<User>> response = scimRequestBuilder.list(User.class, endpointPath)
                                                                  .count(50)
                                                                  .filter("username", Comparator.CO, "ai")
                                                                     .and("locale", Comparator.EQ, "EN")
                                                                  .build()
                                                                  .sortBy("username")
                                                                  .sortOrder(SortOrder.DESCENDING)
                                                                .post() // http method to use (get or post)
                                                                .sendRequest();
if (response.isSuccess()) 
{
  ListResponse<User> returnedUserList = response.getResource();
  // do something with it
}
else if(response.getErrorResponse() == null)
{
  // the response was not an error response as described in RFC7644
  String errorMessage = response.getResponseBody();
}
else
{
  ErrorResponse errorResponse = response.getErrorResponse();
  // do something with it
}
```

#### Send an update request

```java
String id = getIdOfAnExistingUser();
String endpointPath = EndpointPaths.USERS; // holds the value "/Users"
User updateUser = User.builder().nickName("hello world").build();
ServerResponse<User> response = scimRequestBuilder.update(User.class, endpointPath, id)
                                                  .setResource(updateUser)
                                                  .sendRequest();
if (response.isSuccess()) 
{
  User updatedUser = response.getResource();
  // do something with it
}
else if(response.getErrorResponse() == null)
{
  // the response was not an error response as described in RFC7644
  String errorMessage = response.getResponseBody();
}
else
{
  ErrorResponse errorResponse = response.getErrorResponse();
  // do something with it
}
```

#### Send a patch request

```java
final String emailValue = "happy.day@scim-sdk.de";
final String emailType = "fun";
final boolean emailPrimary = true;
final String givenName = "Link";
final String locale = "JAP";

Email email = Email.builder().value(emailValue).type(emailType).primary(emailPrimary).build();
User addingResource = User.builder().emails(Collections.singletonList(email)).build();

String id = getIdOfAnExistingUser();
String endpointPath = EndpointPaths.USERS; // holds the value "/Users"

ServerResponse<User> response = scimRequestBuilder.patch(User.class, EndpointPaths.USERS, randomUser.getId().get())
                                                  .addOperation()
                                                    .path("name.givenname")
                                                    .op(PatchOp.ADD)
                                                    .value(givenName)
                                                  .next()
                                                    .path("locale")
                                                    .op(PatchOp.REPLACE)
                                                    .value(locale)
                                                  .next()
                                                    .op(PatchOp.ADD)
                                                    .valueNode(addingResource)
                                                  .build()
                                                  .sendRequest();
if (response.isSuccess()) 
{
  User updatedUser = response.getResource();
  // do something with it
}
else if(response.getErrorResponse() == null)
{
  // the response was not an error response as described in RFC7644
  String errorMessage = response.getResponseBody();
}
else
{
  ErrorResponse errorResponse = response.getErrorResponse();
  // do something with it
}
```

#### Send a bulk request

The bulk response handling differs from the other requests. This is not directly the fault of the specification its more that in some cases the specification was not clear enough on how the response should be returned which is why I needed to handle several different cases

```java
final String bulkId = UUID.randomUUID().toString();
BulkBuilder builder = scimRequestBuilder.bulk();

Member groupMember = Member.builder().value("bulkId:" + bulkId).type(ResourceTypeNames.USER).build();
Group adminGroup = Group.builder().displayName("admin").members(Arrays.asList(groupMember)).build();

ServerResponse<BulkResponse> response = builder.bulkRequestOperation(EndpointPaths.USERS)
                                                 .data(User.builder().userName("goldfish").build())
                                                 .method(HttpMethod.POST)
                                                 .bulkId(bulkId)
                                               .next()
                                                 .bulkRequestOperation(EndpointPaths.GROUPS)
                                                 .method(HttpMethod.POST)
                                                 .bulkId(UUID.randomUUID().toString()) // required param on post
                                                 .data(groupMember)
                                               .sendRequest();
if (response.isSuccess()) 
{
  BulkResponse bulkResponse = response.getResource();
  // do something with it
}
else if(response.getErrorResponse() == null && response.getResource() == null)
{
  // the response was not an error response as described in RFC7644
  String errorMessage = response.getResponseBody();
}
else if(response.getErrorResponse() == null)
{
  BulkResponse bulkResponse = response.getResource();
  // do something with it (you will find at least one error message in the bulk response)
}
else 
{
  ErrorResponse errorResponse = response.getErrorResponse();
  // do something with it
}
```