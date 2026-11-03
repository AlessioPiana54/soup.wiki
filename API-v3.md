# API v3

The backend serves one HTTP API, under `/api/v3`, on port 8080. The frontend uses only this API,
and every package contribution is reached through it. The list of routes below is the one in
`soup-server/tests/fixtures/api_v3_routes.json`, which `tests/test_legacy_routes.py` compares with
the routes actually served.

## Conventions

- **Requests that change data** (`POST`, `PUT`, `PATCH`, `DELETE`) must carry the header
  `X-Soup-Client: 1`, otherwise `403`; with an `Origin` header, it must be one of
  `SOUP_CORS_ORIGINS` (the app) or the backend's own, otherwise `403`. CORS answers only the
  origins of the app. See [[Security]].
- **Envelope.** Every JSON answer, errors included, is
  `{"http_status_code": <int>, "message": "<text>", "response_data": <data>}`.
- **Errors.** Domain errors map to statuses: invalid input `400`, forbidden `403` (e.g. installing
  packages when it is not allowed), not found `404`, conflict `409` (e.g. deleting an object with
  derived objects), service unavailable `503` (a tool is not reachable). A body over
  `SOUP_MAX_UPLOAD_MB` answers `413`.
- **Ids.** Importers, operations, visualizers and exporters have ids `<package>.<id>`, e.g.
  `csv_ekg.csv`, `ekg_views.graph`.
- **Parameters of a GET** (visualizer data, export) are either `?params=<JSON>` or plain query
  arguments.
- **Fields.** Forms are described by fields `{name, label, type, required, default, help, choices,
  ...}`; the core validates the values before a contribution sees them.

The examples use `curl` against a running stack and the files of the repository.

## Health, tools, preferences

| Method | Route | |
|---|---|---|
| GET | `/api/v3/health` | `{status: "ok" \| "degraded", tools, problems}`; always `200`, the state is in the body. |
| GET | `/api/v3/tools` | The loaded tools, their package and health. |
| GET | `/api/v3/preferences/<key>` | `{key, value}` (`null` if never set). |
| PUT | `/api/v3/preferences/<key>` | JSON `{value}`. |

```sh
curl http://localhost:8080/api/v3/health
curl http://localhost:8080/api/v3/preferences/visualizer.ekg
curl -H "X-Soup-Client: 1" -X PUT -H "Content-Type: application/json" -d '{"value": "ekg_views.graph"}' \
     http://localhost:8080/api/v3/preferences/visualizer.ekg
```

## Import

| Method | Route | |
|---|---|---|
| GET | `/api/v3/importers?filename=<name>` | The importers able to read that file. |
| POST | `/api/v3/imports/inspect` | Multipart `file`, `importer_id` → `{preview, fields}`. |
| POST | `/api/v3/imports/preview` | The same plus `options` (JSON) → `{blocks}`. |
| POST | `/api/v3/imports` | The same plus `name`, `description`, `options` → the new object, `201`. |

```sh
curl "http://localhost:8080/api/v3/importers?filename=order_process.csv"

curl -H "X-Soup-Client: 1" -F file=@soup-app/public/help/order_process.csv -F importer_id=csv_ekg.csv \
     http://localhost:8080/api/v3/imports/inspect

curl -H "X-Soup-Client: 1" -F file=@soup-app/public/help/order_process.csv -F importer_id=csv_ekg.csv \
     -F name=order_process \
     -F 'options={"event_id": "EventID", "timestamp": "Timestamp", "activity": "Activity",
                  "entities": ["Order", "SupplierOrder", "Item", "Invoice", "Payment", "Tray"],
                  "values": ["Actor"]}' \
     http://localhost:8080/api/v3/imports

curl -H "X-Soup-Client: 1" -F file=@soup-packages/ocel/tests/fixtures/orders.json -F importer_id=ocel.ekg -F name=orders \
     http://localhost:8080/api/v3/imports
```

## Workspace

| Method | Route | |
|---|---|---|
| GET | `/api/v3/objects` | The provenance tree: `[{object, package, package_status, package_missing, children}]`. |
| GET | `/api/v3/objects/exists?name=<name>` | `{name, exists}`. |
| GET | `/api/v3/objects/<object_id>` | One object. |
| PUT | `/api/v3/objects/<object_id>` | JSON `{name?, description?}`. |
| DELETE | `/api/v3/objects/<object_id>` | `?cascade=true` also deletes the derived objects; `?force=true` removes from the catalog an object whose package is not active (its data is recorded as orphaned). |
| GET | `/api/v3/objects/<object_id>/thumbnail` | The SVG thumbnail (`image/svg+xml`, served with a Content-Security-Policy that blocks scripts). |
| PUT | `/api/v3/objects/<object_id>/thumbnail` | Raw SVG body; empty removes it. |

```sh
curl http://localhost:8080/api/v3/objects
curl "http://localhost:8080/api/v3/objects/exists?name=order_process"
curl -H "X-Soup-Client: 1" -X PUT -H "Content-Type: application/json" -d '{"description": "The example log"}' \
     http://localhost:8080/api/v3/objects/<id>
curl -H "X-Soup-Client: 1" -X DELETE "http://localhost:8080/api/v3/objects/<id>?cascade=true"
```

## Operations

| Method | Route | |
|---|---|---|
| GET | `/api/v3/operations?objects=<id1>,<id2>` | The operations applicable to the selection. |
| GET | `/api/v3/operations/<op_id>/fields?objects=<ids>` | The fields of its form for those objects. |
| POST | `/api/v3/operations/<op_id>/run` | JSON `{objects, params}` → the created objects, `201`. `objects` is a list of ids or a `{slot: id}` mapping. |

```sh
curl "http://localhost:8080/api/v3/operations?objects=<id>"
curl "http://localhost:8080/api/v3/operations/ekg_analysis.new/fields?objects=<id>"

# an analysis without the events of one activity
curl -H "X-Soup-Client: 1" -X POST -H "Content-Type: application/json" \
     -d '{"objects": ["<id>"], "params": {"name": "without create order",
          "filters": [{"variant": "excludeActivities", "values": {"activities": ["Create_Order"]}}]}}' \
     http://localhost:8080/api/v3/operations/ekg_analysis.new/run

# the aggregated graph
curl -H "X-Soup-Client: 1" -X POST -H "Content-Type: application/json" \
     -d '{"objects": ["<id>"], "params": {"name": "order_process aggregato", "entity_types": ["Order", "Item"]}}' \
     http://localhost:8080/api/v3/operations/ekg_class_graph.build/run

# rebuild the graph of an object in Memgraph
curl -H "X-Soup-Client: 1" -X POST -H "Content-Type: application/json" -d '{"objects": ["<id>"], "params": {"force": true}}' \
     http://localhost:8080/api/v3/operations/ekg.load/run
```

## Visualizers and exporters

| Method | Route | |
|---|---|---|
| GET | `/api/v3/visualizers?kind=<kind>` | The visualizers of a kind (no object needed). |
| GET | `/api/v3/objects/<object_id>/visualizers` | `[{id, label, package, element, module_url}]`. |
| GET | `/api/v3/objects/<object_id>/visualizers/<visualizer_id>/data` | The initial data of the element. |
| POST | `/api/v3/objects/<object_id>/visualizers/<visualizer_id>/actions/<name>` | JSON params → the answer of the action. |
| GET | `/api/v3/objects/<object_id>/exporters` | The exporters with their fields and the extension and MIME of this object's file. |
| GET | `/api/v3/objects/<object_id>/export/<exporter_id>` | The file, as an attachment. |

```sh
curl http://localhost:8080/api/v3/objects/<id>/visualizers
curl http://localhost:8080/api/v3/objects/<id>/visualizers/ekg_views.stats/data

# the graph with the object view (OCEL relationships), at most 100 edges
curl -H "X-Soup-Client: 1" -X POST -H "Content-Type: application/json" -d '{"view": "object", "limit": 100, "relations": ["REL"]}' \
     http://localhost:8080/api/v3/objects/<id>/visualizers/ekg_views.graph/actions/graph

# a query of Interrogazioni
curl -H "X-Soup-Client: 1" -X POST -H "Content-Type: application/json" -d '{"key": "qualifiers", "params": {}}' \
     http://localhost:8080/api/v3/objects/<id>/visualizers/ekg_views.queries/actions/query

# the JSON of the graph, two parts only
curl -o graph.json "http://localhost:8080/api/v3/objects/<id>/export/ekg_views.json?params=%7B%22parts%22%3A%5B%22event_nodes%22%2C%22rel%22%5D%7D"
```

## Packages and frontend

| Method | Route | |
|---|---|---|
| GET | `/api/v3/packages` | Every package: status (`active`, `disabled`, `failed`), version, origin, requirements, contributions, error, dependents. |
| POST | `/api/v3/packages` | Install a zip (multipart `file`; `allow_override=true` to replace a shipped package with a higher version). `403` unless `SOUP_ALLOW_PACKAGE_INSTALL=true`. |
| POST | `/api/v3/packages/<name>/enable` | `409` if a required package is not active. |
| POST | `/api/v3/packages/<name>/disable` | `409` with the dependents if active packages need it; `?cascade=true` disables them too. |
| DELETE | `/api/v3/packages/<name>` | Uninstall an installed package (shipped ones can only be disabled). `403` unless installation is allowed. |
| GET | `/api/v3/packages/<name>/app/<path>` | The files of the package's `app/dist`, each with its own ETag (version, size and modification time of the file): a rebuilt bundle is fetched again even with the same version. |
| GET | `/api/v3/frontend/manifest` | `[{name, version, module_url, requires}]` of the active packages with an `app/` part, dependencies first. |

```sh
curl http://localhost:8080/api/v3/packages
curl -H "X-Soup-Client: 1" -X POST "http://localhost:8080/api/v3/packages/ekg_class_graph/disable"
curl -H "X-Soup-Client: 1" -X POST "http://localhost:8080/api/v3/packages/ekg_class_graph/enable"
curl -H "X-Soup-Client: 1" -F file=@soup-packages/dist/records-1.0.0.zip http://localhost:8080/api/v3/packages
curl http://localhost:8080/api/v3/frontend/manifest
```

The zip of the last example is the one built in [[Writing a package]].

## All the routes

| Method | Route |
|---|---|
| GET | `/api/v3/frontend/manifest` |
| GET | `/api/v3/health` |
| GET | `/api/v3/importers` |
| POST | `/api/v3/imports` |
| POST | `/api/v3/imports/inspect` |
| POST | `/api/v3/imports/preview` |
| GET | `/api/v3/objects` |
| DELETE | `/api/v3/objects/<object_id>` |
| GET | `/api/v3/objects/<object_id>` |
| PUT | `/api/v3/objects/<object_id>` |
| GET | `/api/v3/objects/<object_id>/export/<exporter_id>` |
| GET | `/api/v3/objects/<object_id>/exporters` |
| GET | `/api/v3/objects/<object_id>/thumbnail` |
| PUT | `/api/v3/objects/<object_id>/thumbnail` |
| GET | `/api/v3/objects/<object_id>/visualizers` |
| POST | `/api/v3/objects/<object_id>/visualizers/<visualizer_id>/actions/<name>` |
| GET | `/api/v3/objects/<object_id>/visualizers/<visualizer_id>/data` |
| GET | `/api/v3/objects/exists` |
| GET | `/api/v3/operations` |
| GET | `/api/v3/operations/<op_id>/fields` |
| POST | `/api/v3/operations/<op_id>/run` |
| GET | `/api/v3/packages` |
| POST | `/api/v3/packages` |
| DELETE | `/api/v3/packages/<name>` |
| GET | `/api/v3/packages/<name>/app/<path:path>` |
| POST | `/api/v3/packages/<name>/disable` |
| POST | `/api/v3/packages/<name>/enable` |
| GET | `/api/v3/preferences/<key>` |
| PUT | `/api/v3/preferences/<key>` |
| GET | `/api/v3/tools` |
| GET | `/api/v3/visualizers` |
