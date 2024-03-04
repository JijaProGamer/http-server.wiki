# To create a new http server, run

```js
const httpServer = require("/path/to/http-server");
const server = new httpServer.httpServer();
```

To listen to a port and (optional) ip, with a optional callback, run

```js
server.listen(3000, "127.0.0.1", function() {
  console.log("Server listening on 127.0.0.1:3000");
})
```

You can use HEAD, GET, POST, PUT, PATCH or OPTIONS.

## NOTE: HEAD is just like GET, but has no body, only headers. OPTIONS has no body, and only response codes 200 and 204 are allowed.

You should also learn the [request](https://github.com/JijaProGamer/http-server/wiki/Request-class) and [response](https://github.com/JijaProGamer/http-server/wiki/Response-class) classes.

```js
server.get("/", (req, res) => {
    res.sendFile(path.join(__dirname, "/example.html"));
})

server.post("/form", (req, res) => {
    console.log(req)

    res.statusCode = 201;
    res.send();
})

server.put("/form", (req, res) => {
    console.log(req)

    res.statusCode = 201;
    res.send();
})

server.patch("/form", (req, res) => {
    console.log(req)

    res.statusCode = 201;
    res.send();
})

// Wildcards
server.get("/video/*", (req, res) => {
    let videoFilePath = path.join(__dirname, "/BigBuckBunny.mp4")

    res.headers = {
        ['Content-Type']: 'video/mp4',
        ['Content-Length']:  fs.statSync(videoFilePath).size,
        ['Accept-Ranges']: 'bytes',
        ['Content-Disposition']: 'inline; filename=video.mp4'
    }

    fs.createReadStream(videoFilePath).pipe(res.stream);
})

server.head("/video/*", (req, res) => {
    let videoFilePath = path.join(__dirname, "/BigBuckBunny.mp4")

    res.headers = {
        ['Content-Type']: 'video/mp4',
        ['Content-Length']:  fs.statSync(videoFilePath).size,
        ['Accept-Ranges']: 'bytes',
        ['Content-Disposition']: 'inline; filename=video.mp4'
    }

    fs.createReadStream(videoFilePath).pipe(res.stream);
})
```

To read about middleware, check [this](https://github.com/JijaProGamer/http-server/wiki/Middleware).