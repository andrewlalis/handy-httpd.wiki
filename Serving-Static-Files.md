Handy-httpd comes with a built-in request handler that's designed for serving static content from a directory: the `FileResolvingHandler`.

```d
import handy_httpd;
import handy_httpd.handlers.file_resolving_handler;

void main() {
	auto s = new HttpServer(new FileResolvingHandler("static"));
	s.start();
}
```

The snippet above will start a server that serves files from within a `./static/` directory, relative to the server's current working directory. So then, if a client sends a request to your server via `http://localhost:8080/cat.png`, the server will attempt to serve the file `./static/cat.png` to the client.

The `FileResolvingHandler` uses a predefined mime type mapping in order to respond with the correct content type for whatever file is being served. This mapping contains most common file formats you'll find on the web, and you can view the entire list in the source code [here](https://github.com/andrewlalis/handy-httpd/blob/13d9c40e789d76495ef773df2b7193caa20e9389/source/handy_httpd/handlers/file_resolving_handler.d). If you want to serve files whose types aren't in the predefined mapping, you can add them like so:

```d
import handy_httpd;
import handy_httpd.handlers.file_resolving_handler;

void main() {
	auto s = new HttpServer(new FileResolvingHandler("static")
		.registerMimeType(".apng", "image/apng")
		.registerMimeType(".my-data", "application/my-data"));
	s.start();
}
```

> If you feel that the predefined mime type mapping that comes bundled with handy-httpd is incomplete, please make an issue or pull request to add any missing types.