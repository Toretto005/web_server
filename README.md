# Webserv

Webserv is a C++98 HTTP/1.1 server built for the 1337 curriculum. It uses Linux's `epoll` API to handle socket events and a plain-text configuration file to define listening addresses and routes.

## Features

- Serve static files with MIME types, configurable index files, and optional directory listings.
- Enable `GET`, `POST`, and `DELETE` per location.
- Configure uploads, request body limits, redirects, and custom error pages.
- Run Python or PHP CGI scripts on locations with CGI enabled.

## Run locally

Build on Linux or inside a Linux VM. The supplied Makefile needs Make and a C++ compiler with C++98 and AddressSanitizer support. Use `curl` to try the example.

```sh
git clone https://github.com/Toretto005/web_server.git
cd web_server
make

mkdir -p www
printf '<h1>Hello from Webserv</h1>\n' > www/index.html
```

Save this configuration as `local.conf` in the repository directory. It serves static files on the loopback interface.

```text
server
{
    port = 8080
    host = 127.0.0.1
    server_name = localhost
    body_size_limit = 1048576

    location = /
    [
        method = GET
        root = ./www
        default = index.html
        cgi = off
        autoindex = off
    ]
}
```

Start the server from that same directory with `./webserv local.conf`. Open `http://127.0.0.1:8080/index.html` in a browser or run this from another terminal.

```sh
curl -i http://127.0.0.1:8080/index.html
```

## Configuration

| Directive | Purpose |
| --- | --- |
| `host`, `port` | Address and port the server listens on |
| `server_name` | Name assigned to the server block |
| `body_size_limit` | Maximum request body size in bytes |
| `location` | Route and its settings |
| `method` | Space-separated list of allowed HTTP methods |
| `root`, `default` | Document directory and optional index file |
| `autoindex` | Enables directory listings with `on` |
| `upload` | Existing directory for uploaded request bodies |
| `cgi` | Enables CGI with `on`. The code uses `/usr/bin/python3` and `/usr/bin/php-cgi` |
| `redirect`, `error_page` | Redirect destinations and custom HTTP error pages |

The bundled [configuration](config_file.conf) expects an existing `../www/www` directory relative to where you start the program. The local example above uses a document directory created inside the repository.

## Source layout

- [`srcs/WebServer.cpp`](srcs/WebServer.cpp) manages listeners, client connections, and the event loop.
- [`srcs/conf.cpp`](srcs/conf.cpp) parses and validates configuration.
- [`srcs/Request.cpp`](srcs/Request.cpp) and [`srcs/Response.cpp`](srcs/Response.cpp) handle HTTP parsing and response generation.
- [`srcs/methods.cpp`](srcs/methods.cpp) implements the request handlers.
- [`includes/`](includes/) contains the class declarations.
