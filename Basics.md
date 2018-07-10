# Client
This is OkHttpClient wrapper created for easy building and send requests.

#### Get example:
```kotlin
client.get("/apiUrl")
```
#### Post example:
```kotlin
client.post(
    url = "/apiUrl",
    body = params("name" to "value")
)
```

## Builder
**Wrapper builder provides the extra methods with new client features:**

```kotlin
allTimeouts(timeout: Long, unit: TimeUnit): Builder
```
Configure the OkHttpClient read, write and connect timeouts with passed values.

```kotlin
baseUrl(url: String): Builder
```
Set up basic url. This convenient way to define API uri. So instead https://localhost/users you can write in request builder only /users

```kotlin
addRequestProcessor(processor: RequestProcessor): Builder
```
See RequestProcessor // link to wiki here

```kotlin
addResponseProcessor(processor: ResponseProcessor): Builder
```
See ResponseProcessor // link to wiki here

```kotlin
storageProvider(storageProvider: StorageProvider): Builder
```
See StorageProvider // link to wiki here

```kotlin
cookiesFileName(fileName: String): Builder
```
If you have specified cookie file in a directory provided by StorageProvider

```kotlin
cookieManager(cookieManager: CookieManager): Builder
```
Set up CookieManager. By default set CookieManager with CookiePolicy.ACCEPT_ALL
```kotlin
userAgent(agent: String): Builder
```
Set up custom User-Agent header

## ProcessorStore
You can receive ProcessorStore by calling ``` getProcessorStore() ``` in Client class. By ProcessorStore you can register, get and remove RequestProcessors and ResponseProcessors.

```kotlin
fun registerRequestProcessor(requestProcessor: RequestProcessor)
      
fun removeRequestProcessor(requestProcessor: RequestProcessor)
      
fun getRequestProcessors(): List<RequestProcessor>
      
fun registerResponseProcessor(responseProcessor: ResponseProcessor)
      
fun removeResponseProcessor(responseProcessor: ResponseProcessor)
       
fun getResponseProcessors(): List<ResponseProcessor>
```

### RequestProcessor
The convenient way to prepare Request before sending instead of Interceptor.
You able to operate okhttp3.Request.Builder and use Client.
Example: 
```kotlin
class TokenRequestProcessor(private val token: String) : RequestProcessor {
    override fun process(client: Client, requestBuilder: Request.Builder): Request.Builder {
        if (token.isNotEmpty()) {
            requestBuilder.addHeader("Authorization", "Bearer $token")
	}
	return requestBuilder
    }
}
```

For providing your RequestProcessor you need to implement ``` RequestProcessor ``` 
 and register it in Client builder (// link to builder wiki section) or in ProcessorStore (// link to it in wiki)

### ResponseProcessor
The convenient way to check response instead of Interceptor.
You able to operate with okhttp3.Response. 
_NOTE: in ResponseProcessor pass clone of original response, because Response is closable._
Now you do not need to proceed chain to get a response and clone a response to avoid closed response exception.
Example:
```kotlin
class AuthResponseProcessor : ResponseProcessor {
    override fun process(response: Response) {
        if (response.code() == 401)
	    throw AuthException()
    }
}
```

## Sending Requests
### Params
Instead of standard Java builder pattern
```kotlin
FormBody.Builder()
    .add("name1", "value1")
    .add("name2", "value2")
    .add("name3", "value3")
    .build()
```
Was created the mutable collection Params which used Kotlin features
```kotlin
params(
    "name1" to "value1",
    "name2" to "value2",
    "name3" to "value3"
)
```
Factory method ``` Params.of() ```  is the same as ``` params ``` function wrote above

``` Params.from(Map<String, String>) ``` create params from Map 

### Get
Example:
```kotlin
client.get("/apiUrl") 
```
Have parameters:
* ``` url: String ``` - api url (if you define baseUrl in ``` Client ```) in request as ``` baseUrl + apiUrl ```
* ``` customUrl: String? ``` - full url used if need ignore api and base urls
* ``` query: Params? ``` - url query, used if not null
* ``` headers: Params? ``` - headers used if not null

For sending requests use Kotlin DSL
```kotlin
client.get(
   url = "/apiUrl",
   headers = params("Authorization" to "Bearer $token")
) 
```

### Post
Example:
```kotlin
client.post(
    url = "/apiUrl",
    body = params("name" to "value")
)
```
Have parameters:
* ``` url: String ``` - api url (if you define baseUrl in ``` Client ```) in request as ``` baseUrl + apiUrl ```
* ``` customUrl: String? ``` - full url used if need ignore api and base urls
* ``` body: Params ``` - request body, demands parameter
* ``` headers: Params? ``` - headers used if not null

### JsonPost
Example:
```kotlin
client.jsonPost(
    url = "/apiUrl",
    json = myJson
)
```
Have parameters:
* ``` url: String ``` - api url (if you define baseUrl in ``` Client ```) in request as ``` baseUrl + apiUrl ```
* ``` customUrl: String? ``` - full url used if need ignore api and base urls
* ``` json: String ``` - json body, demands parameter
* ``` headers: Params? ``` - headers used if not null

### Send using RequestMethod
Response, String and Call will be mapped automatically 
```kotlin
	val method = GetMethod<String>().apply {
		url = "/api/something"
	}

	// String will be mapped automatically
	val expectedString = client.send(String::class, method)
	val responseString = expectedString.block()
```
This method return instance of Expected 
We can invoke Expected to get our mapped response in different ways
```kotlin
expected.block() // synchronous operation
expected.async() // asynchronous operation
expected.fakeAsync() // synchronous operation wrapped in CompletableFuture
```

For mapping response to custom model we need create mapper 

Our model:
```kotlin
data class AwesomeModel(
		val info1: String,
		val info2: String
)
```

For creating mapper need implement ResponseMapper interface
```kotlin
class AwesomeModelResponseMapper : ResponseMapper<AwesomeModel> {
	override fun map(response: Response): AwesomeModel {
		val body = response.stringBody()
		return AwesomeModel("", body!!)
	}
}
```

And send it via client 
```kotlin
	val method2 = GetMethod<AwesomeModel>().apply {
		url = "/api/something/awesome"
		responseMapper = AwesomeModelResponseMapper::class
	}

	val awesomeResponse = client.send(AwesomeModel::class, method2).block()
```