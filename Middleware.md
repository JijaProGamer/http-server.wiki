To use middleware, call

```js
function middleWare1(request, response, next){
  if(request.url == "/admin") { // we dont like admin, so to disable that wildcard request and further middleware/listeners, dont call next.
    request.statusCode = 403;
    return request.send();
 }

 next();
}

server.use(middleWare1);
server.use(middleWare2);
...
server.use(middleWare_n);

server.get("/*", (req, res) => {
   res.send("Sent file!");
})
```

The server will always call all middleware, in the order set, and then the listener.
Normal listeners will be prioritized rather than wildcard, if 2 listeners match the same request.


http-server comes with some middleware.

```
const httpServer = require("/path/to/http-server");
const server = new httpServer.httpServer();

server.use(httpServer.parsers.form) // checks if the Content-Type header is multipart/form-data or application/x-www-form-urlencoded, and parses the body, placing the parsed object into request.body, overwriting the old buffer body.
server.use(httpServer.parsers.json) // checks if the Content-Type header is application/json, and parses the body, placing the parsed object into request.body, overwriting the old buffer body. If JSON.parse fails, it will set request.body to null.
```