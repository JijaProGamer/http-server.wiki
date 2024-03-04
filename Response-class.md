The response class has the following properties:

## statusCode

The integer status code to sent while sending the headers

## headers

The headers object to by the client. keys are automatically made lowercase.

## cookies

A object with all the cookies to sent to the client.
The cookie class has the following properties:

* value - The value of the cookie
* secure - If the cookie is HTTPS only (default false)
* httpOnly - If the cookie is HTTP only (cannot be modified by javascript, default false)
* priority - If the cookie is high priority (Low priority cookies will be deleted first, default "")
* domain - The domain set by the cookie (default "")
* path - The path the cookie is present in (default "/")
* sameSite - The same site value of the cookie (default "Lax")
* expires - The moment when the cookie should expire (default 1970-01-01T00:00:00.000Z)

## sentHeaders

true if the headers have been sent already, false otherwise.

## isOpen

true if the socket is still open, false otherwise.

## sendHeaders

Function that sends the status code, headers and cookies to the client.
Throws a error if isOpen is false.
Throws a error if sentHeaders is true;

## send(Buffer/String message)

Sends the message to the client. Also sends the headers if they weren't sent already.
Messages too big (several megabytes) could cause network errors, so be sure to send smaller packets.
Throws a error if isOpen is false.

## sendFile(string filePath)

Reads the file and sends the contents using send. Will error with files too big.
Throws a error if isOpen is false.

## stream

A Writable stream. use write or pipe to write directly to send. Only supports buffer input for chunks.
Throws a error if isOpen is false.

When piping, if the piped stream is closed, then the socket will be closed too.