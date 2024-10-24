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

## Headers

### Request

* [append()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/append)
  * ❌ not needed, request headers should be read-only
* [delete()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/delete)
  * ❌ not needed, request headers should be read-only
* [entries()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/entries)
  * 😐 maybe but is it fast?
* [forEach()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/forEach)
  * 😐 maybe but is it fast?
* [get()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/get)
  * ✅ yes of course
* [getSetCookie()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/getSetCookie)
  * ❌ `set-cookie` is a response header, it feels weird to have this for requests
* [has()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/has)
  * ✅ yes, maybe
* [keys()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/keys)
  * 😐 entries and/or forEach should be enough
* [set()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/set)
  * ❌ not needed, request headers should be read-only
* [values()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/values)
  * 😐 entries and/or forEach should be enough

Ideas to add:

* `getNumber()` to get a request header value as a `number`
* `getDate()` to get a request header value as a `date`

### Response

* [append()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/append)
  * 😐 do we really need this? apart from `set-cookie`, I don't see how
* [delete()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/delete)
  * ✅ yes of course
* [entries()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/entries)
  * 😐 maybe but is it fast?
* [forEach()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/forEach)
  * 😐 maybe but is it fast?
* [get()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/get)
  * ✅ yes of course
* [getSetCookie()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/getSetCookie)
  * ✅ yes, maybe
* [has()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/has)
  * ✅ yes of course
* [keys()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/keys)
  * 😐 entries and/or forEach should be enough
* [set()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/set)
  * ✅ yes of course
* [values()](https://developer.mozilla.org/en-US/docs/Web/API/Headers/values)
  * 😐 entries and/or forEach should be enough

Ideas to add:

* `getNumber()` to get a response header value as a `number`
* `getDate()` to get a response header value as a `date`
* `set()`
  * should delete when the value is undefined or null
  * should append when the name is `set-cookie`
* `setNumber()` to set a response header value as a `number`
* `setDate()` to set a response header value as a `date`
* `deleteMany()` with a regex
* `deleteAllExcept()` with an array of headers to keep

## URL

* [hash](https://developer.mozilla.org/en-US/docs/Web/API/URL/hash)
  * ❌ Not received by the server
* [host](https://developer.mozilla.org/en-US/docs/Web/API/URL/host)
  * ✅ Yes `hostname:port`
  * Easily accessible on request header `host`
  * Should be combined with `x-forwarded-host`
* [hostname](https://developer.mozilla.org/en-US/docs/Web/API/URL/hostname)
  * 😐 Maybe
  * Can be guessed from request header `host`
* [href](https://developer.mozilla.org/en-US/docs/Web/API/URL/href)
  * ❌ Not really useful
* [origin](https://developer.mozilla.org/en-US/docs/Web/API/URL/origin)
  * ❌ Not really useful
* [password](https://developer.mozilla.org/en-US/docs/Web/API/URL/password)
  * ❌ Does not make much sense for a received request
* [pathname](https://developer.mozilla.org/en-US/docs/Web/API/URL/pathname)
  * ✅ Yes
* [port](https://developer.mozilla.org/en-US/docs/Web/API/URL/port)
  * 😐 Maybe
  * Can be guessed from request header `host`
* [protocol](https://developer.mozilla.org/en-US/docs/Web/API/URL/protocol)
  * ✅ Yes
  * Can be guessed with `req.connection.encrypted`
  * Should be combined with `x-forwarded-host`
* [search](https://developer.mozilla.org/en-US/docs/Web/API/URL/search)
  * ❌ Search params is enough
* [searchParams](https://developer.mozilla.org/en-US/docs/Web/API/URL/searchParams)
  * ✅ Yes
* [username](https://developer.mozilla.org/en-US/docs/Web/API/URL/username)
  * ❌ Does not make much sense for a received request

## What we need in a context:

* Request
  * a timestamp when the request was received
  * a random ID (tracing, logs...)
  * the IPs from the original client (through CDNs)
  * the HTTP version used by the direct client (not the CDN)
  * the method
  * the URL
    * scheme
    * hostname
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