# Request, response and context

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