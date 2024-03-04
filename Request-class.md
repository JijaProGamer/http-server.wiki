The request class has the following properties:

## host

The host string sent by the client

## headers

The headers object sent by the client, the keys being lowercase.

## body

The body sent by the client. It's a buffer by default, unless modified by middleware.

## method

The string method used by the client. All uppercase.

## ip

The string ip of the client. Will use the ip provided by the proxy header if httpServer.trustProxy is set to true.

## ips.socket

The socket ip of the client. Will use the ip of the proxy if httpServer.trustProxy is set to true, or the ip of the client if no proxy is detected.

## ips.proxy

The first proxy in the X-Forwarded-For header. Other proxies than the first are discarded for security purposes.

## url

The string directory used by the proxy, in the format "/page1/page2/etc". Only the raw directory is present, with wildcards ignored.

## cookies

A object with all the cookies present.
The cookie class has the following properties:

* value - The value of the cookie
* secure - If the cookie is HTTPS only (default false)
* httpOnly - If the cookie is HTTP only (cannot be modified by javascript, default false)
* priority - If the cookie is high priority (Low priority cookies will be deleted first, default "")
* domain - The domain set by the cookie (default "")
* path - The path the cookie is present in (default "/")
* sameSite - The same site value of the cookie (default "Lax")
* expires - The moment when the cookie should expire (default 1970-01-01T00:00:00.000Z)