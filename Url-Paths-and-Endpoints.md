Handy-httpd provides a request handler that can map specific Ant-style url patterns to specific request handlers: the `PathDelegatingHandler`. In the following example, we build a set of endpoints, each with their own handler.

```d
import handy_httpd.server;
import handy_httpd.responses;
import handy_httpd.handlers.path_delegating_handler;
import handy_httpd.handlers.file_resolving_handler;
import std.stdio;

void main() {
	auto handler = new PathDelegatingHandler()
		.addPath("/home", simpleHandler((ref request, ref response) {response.okResponse();})))
		.addPath("/users", simpleHandler((ref request, ref response) {response.okResponse();})))
		.addPath("/users/{id}", simpleHandler((ref request, ref response) {
			writefln!"User %s sent a request!"(request.pathParams["id"]);
			response.okResponse();
		}))
		.addPath("/files/**", new FileResolvingHandler("static-files"));

	HttpServer server = new HttpServer(handler);
	server.start();
}
```

The `PathDelegatingHandler` allows you to register an `HttpRequestHandler` for specific path patterns. These patterns allow for some basic Ant-style path matching:

`**` will match any substring in a path, including multiple segments.
```
/users/**
  WILL match: /users
  WILL match: /users/123
  WILL match: /users/abc/123
  WILL NOT match: /user
```

`*` will match a single segment in a path.
```
/users/*
  WILL match: /users/123
  WILL match: /users/a
  WILL NOT match: /users/a/b
```

`?` will match a single character in a path.
```
/users/?
  WILL match: /users/a
  WILL match: /users/1
  WILL NOT match: /users/123
  WILL NOT match: /users
```

### Path Parameters
Often times, you will want to extract certain data from parts of a URL. You can do this for any handlers which are registered with a `PathDelegatingHandler`. Such handlers, when their `handle` method is invoked, will have their `request` parameter's `pathParams` populated with the parsed path parameters. Let's look at an example:

```d
import handy_httpd.responses;
import handy_httpd.handlers.path_delegating_handler;
import std.conv;
import std.string;

auto handler = new PathDelegatingHandler()
	.addPath("/users/{id}", simpleHandler((ref request, ref response) {
		ulong userId = request.pathParams["id"].to!ulong;
		response.writeBody(format!"Hello, %d"(userId));
	}));
```