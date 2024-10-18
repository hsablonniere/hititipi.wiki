# Request, response and context

## Request

Here's what we can find in a standard Request and when it's useless when received by a server:

* constructor
  * ❌
* properties
  * ✅ [body](https://developer.mozilla.org/en-US/docs/Web/API/Request/body)
  * 😐 [bodyUsed](https://developer.mozilla.org/en-US/docs/Web/API/Request/bodyUsed)
  * ❌ [cache](https://developer.mozilla.org/en-US/docs/Web/API/Request/cache)
  * ❌ [credentials](https://developer.mozilla.org/en-US/docs/Web/API/Request/credentials)
  * ❌ [destination](https://developer.mozilla.org/en-US/docs/Web/API/Request/destination)
  * ✅ [headers](https://developer.mozilla.org/en-US/docs/Web/API/Request/headers)
  * ❌ [integrity](https://developer.mozilla.org/en-US/docs/Web/API/Request/integrity)
  * ❌ [keepalive](https://developer.mozilla.org/en-US/docs/Web/API/Request/keepalive)
  * ✅ [method](https://developer.mozilla.org/en-US/docs/Web/API/Request/method)
  * ❌ [mode](https://developer.mozilla.org/en-US/docs/Web/API/Request/mode)
  * ❌ [redirect](https://developer.mozilla.org/en-US/docs/Web/API/Request/redirect)
  * ❌ [referrer](https://developer.mozilla.org/en-US/docs/Web/API/Request/referrer)
  * ❌ [referrerPolicy](https://developer.mozilla.org/en-US/docs/Web/API/Request/referrerPolicy)
  * ❌ [signal](https://developer.mozilla.org/en-US/docs/Web/API/Request/signal)
  * ✅ [url](https://developer.mozilla.org/en-US/docs/Web/API/Request/url)
* methods
  * ✅ [arrayBuffer()](https://developer.mozilla.org/en-US/docs/Web/API/Request/arrayBuffer)
  * ✅ [blob()](https://developer.mozilla.org/en-US/docs/Web/API/Request/blob)
  * ✅ [bytes()](https://developer.mozilla.org/en-US/docs/Web/API/Request/bytes)
  * 😐 [clone()](https://developer.mozilla.org/en-US/docs/Web/API/Request/clone)
  * ✅ [formData()](https://developer.mozilla.org/en-US/docs/Web/API/Request/formData)
  * ✅ [json()](https://developer.mozilla.org/en-US/docs/Web/API/Request/json)
  * ✅ [text()](https://developer.mozilla.org/en-US/docs/Web/API/Request/text)

## Response

Here's what we can find in a standard Response and when it's useless when sent by a server:

* constructor
  * ✅ [Blob](https://developer.mozilla.org/en-US/docs/Web/API/Blob)
  * ✅ [ArrayBuffer](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/ArrayBuffer)
  * ✅ [TypedArray](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/TypedArray)
  * ✅ [DataView](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/DataView)
  * ✅ [FormData](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
  * ✅ [ReadableStream](https://developer.mozilla.org/en-US/docs/Web/API/ReadableStream)
  * ✅ [URLSearchParams](https://developer.mozilla.org/en-US/docs/Web/API/URLSearchParams)
  * ✅ [String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
* properties
  * ✅ [body](https://developer.mozilla.org/en-US/docs/Web/API/Response/body)
  * 😐 [bodyUsed](https://developer.mozilla.org/en-US/docs/Web/API/Response/bodyUsed)
  * ✅ [headers](https://developer.mozilla.org/en-US/docs/Web/API/Response/headers)
  * 😐 [ok](https://developer.mozilla.org/en-US/docs/Web/API/Response/ok)
  * ❌ [redirected](https://developer.mozilla.org/en-US/docs/Web/API/Response/redirected)
  * ✅ [status](https://developer.mozilla.org/en-US/docs/Web/API/Response/status)
  * ❌ [statusText](https://developer.mozilla.org/en-US/docs/Web/API/Response/statusText)
  * ❌ [type](https://developer.mozilla.org/en-US/docs/Web/API/Response/type)
  * ❌ [url](https://developer.mozilla.org/en-US/docs/Web/API/Response/url)
* static methods
  * 😐 [error()](https://developer.mozilla.org/en-US/docs/Web/API/Response/error_static)
  * ✅ [json()](https://developer.mozilla.org/en-US/docs/Web/API/Response/json_static)
  * ✅ [redirect()](https://developer.mozilla.org/en-US/docs/Web/API/Response/redirect_static)
* methods
  * ❌ [arrayBuffer()](https://developer.mozilla.org/en-US/docs/Web/API/Response/arrayBuffer)
  * ❌ [blob()](https://developer.mozilla.org/en-US/docs/Web/API/Response/blob)
  * ❌ [bytes()](https://developer.mozilla.org/en-US/docs/Web/API/Response/bytes)
  * ❌ [clone()](https://developer.mozilla.org/en-US/docs/Web/API/Response/clone)
  * ❌ [formData()](https://developer.mozilla.org/en-US/docs/Web/API/Response/formData)
  * ❌ [json()](https://developer.mozilla.org/en-US/docs/Web/API/Response/json)
  * ❌ [text()](https://developer.mozilla.org/en-US/docs/Web/API/Response/text)

## What we need in a context:

* Request
  * a timestamp when the request was received
  * a random ID (tracing, logs...)
  * the IPs from the original client (through CDNs)
  * the HTTP version used by the direct client (not the CDN)
  * the method
  * the URL
    * scheme
    * host
    * port
    * path
    * search
  * headers
  * body
* Response
  * status code
  * headers
  * body
  * modification date
  * etag

## Things that require special handling:

* early hints
* web sockets