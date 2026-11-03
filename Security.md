# Security

SOUP is a tool for **local use**, on the machine that runs it: it has no users and no login, and
Memgraph has no password. The protections below keep it that way: nobody on the network reaches
it, and no other site open in the browser can use it.

## Ports on 127.0.0.1

`docker-compose.yaml` publishes every port on `127.0.0.1` only:

| Port | Service |
|---|---|
| `127.0.0.1:4200` | The app (nginx). |
| `127.0.0.1:8080` | The API `/api/v3` and the package bundles. |
| `127.0.0.1:7687`, `127.0.0.1:7444` | Memgraph (Bolt, HTTP): no user, no password. |
| `127.0.0.1:3300` | Memgraph Lab. |

Another computer on the same network cannot open them. Do not change the mappings to `0.0.0.0`
(or remove the `127.0.0.1:` prefix), and do not put SOUP behind a public address: whoever reached
the ports could read and change every dataset, and with Memgraph run any query.

## How the app reaches the backend

The app is a static site served by nginx; it runs in the browser, which calls the backend directly at
`http://127.0.0.1:8080/api/v3` (`soup-app/src/environments/environment.ts`, used by `ng serve` and by
the image). nginx has no proxy to the backend. The bundles of the packages are loaded from the
backend in the same way (`import()` of `/api/v3/packages/<name>/app/...`).

## Requests from other sites

A site open in the same browser could send requests to `http://127.0.0.1:8080`. Three rules stop
it:

1. **CORS only for the app.** The backend answers CORS only to the origins of `SOUP_CORS_ORIGINS`
   (default `http://localhost:4200` and `http://127.0.0.1:4200`). A page of another origin gets no
   `Access-Control-Allow-Origin`: the browser does not let it read the answers.
2. **A header on every change.** Every request that changes data (`POST`, `PUT`, `PATCH`, `DELETE`
   under `/api/v3`) must carry `X-Soup-Client: 1`; without it the backend answers `403` and changes
   nothing. The app adds it with an HTTP interceptor (`soup-app/src/app/core/v3/soup-client.interceptor.ts`)
   to its requests to the backend, and only to those; the visualizers of the packages call the
   backend through the app (`context.action`), so they have it too. A page of another site cannot
   add a custom header without a CORS preflight, which the backend refuses for its origin.
3. **The origin, in depth.** A request that changes data and has an `Origin` header that is neither
   one of `SOUP_CORS_ORIGINS` nor the backend's own (`http://127.0.0.1:8080`) gets `403` even with
   the header.

Requests without `Origin` (curl, scripts, tests) need only the header:

```sh
curl -X PUT -H "X-Soup-Client: 1" -H "Content-Type: application/json" \
  -d '{"value": "ekg_views.graph"}' http://127.0.0.1:8080/api/v3/preferences/visualizer.ekg
```

To serve the app from another address (for example `ng serve --port 4300`), add its origin:
`SOUP_CORS_ORIGINS=http://localhost:4300` (comma-separated; it replaces the default list). The
e2e backend (`tests/e2e_server.py`) allows the e2e app on 4201.

The rules are in `soup-server/soup/api/security.py` (`mutation_refusal`) and in the CORS of
`soup/api/flask_app.py`; `soup-server/tests/test_api_v3_security.py` tests them.

## Packages installed at runtime

**Installing a package runs its code** with the privileges of the server (its `server/` part) and of
the browser (its `app/` part): install only packages you trust. Installation is off by default
(`SOUP_ALLOW_PACKAGE_INSTALL=false`: install and uninstall answer `403`); the `docker-compose.yaml`
of local use turns it on. A zip is validated before any of its code is imported (size, paths,
symbolic links, manifest, `api_version`, `python_dependencies`, `requires`), and only its
`app/dist` is served to the browser. See [[Writing a package]].

## Other points

- **No Docker socket.** The backend has no access to the Docker daemon and runs as an unprivileged
  user; the `docker` storage (`SOUP_STORAGE_KIND=docker`) needs the socket and is for a backend run
  from the sources only.
- **`SOUP_DEBUG`** turns on the Werkzeug debugger of `app.py`, which runs Python code for whoever
  reaches the port: local development only; `wsgi.py` (the image) never reads it.
- **Cypher** always travels as a parameterized `Query`; identifiers go through `ident()`; operators
  come from closed lists; user values never enter the text of a query.
- **Thumbnails** (SVG from the packages) are served with a Content-Security-Policy that blocks
  scripts.
