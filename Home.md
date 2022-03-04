Welcome to the handy-httpd wiki! Use this resource to learn more about how to use the handy-httpd server.

[Get the library on code.dlang.org](https://code.dlang.org/packages/handy-httpd)

# About

Handy-httpd is a simple HTTP server that uses a thread-per-client architecture, and a worker thread pool for processing incoming requests. The server uses a single [`HttpRequestHandler`](https://handy-httpd.dpldocs.info/v2.0.0/handy_httpd.handler.HttpRequestHandler.html) to handle each request. When constructing a `new HttpServer`, you should provide a handler for the server to use, as well as specify any other settings.

> By default, the server will use a [`noOpHandler`](https://handy-httpd.dpldocs.info/v2.0.0/handy_httpd.handler.noOpHandler.html) that returns *503 Not Implemented* for any request.

While you are free to write your own request handler from scratch, handy-httpd also ships with a few basic handlers that take care of the more mundane tasks. You can find these in the [`handlers`](https://handy-httpd.dpldocs.info/v2.0.0/handy_httpd.handlers.html) module. Here are some of the handlers which handy-httpd provides:

- A [[FileResolvingHandler|Serving Static Files]] for serving static content from a directory.
- A [[PathDelegatingHandler|Url Paths and Endpoints]] for performing basic path matching to delegate requests for certain paths, to certain handlers. Useful for making your classic REST endpoints.

Once you've initialized your server and set up its request handler, call the server's `start()` method to start it. Note that this will start the server on the current thread, and will block until the server is shut down.