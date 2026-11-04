# Architecture

SOUP follows the plug-in model of [ProM](https://promtools.org/): a small core that only mediates,
and packages that contribute everything else.

```
soup-app/        host frontend (Angular 21): workspace, import, object page, packages page
soup-server/     host backend (Python 3.12, Flask 3.1)
  soup/core/     the mediator: packages, contributions, routers, workspace, tools, events
  soup/api/      the HTTP layer (/api/v3), the only module that imports Flask
  app.py         Flask development server;  wsgi.py: waitress, used by the image
soup-packages/   the packages (server/ + app/ each) and sdk/ (@soup/sdk)
```

| ProM | SOUP |
|---|---|
| Package | Package in `soup-packages/` or installed from a zip at `/packages` |
| Object pool | Workspace (`/workspace`), with the provenance of the objects |
| `@Plugin` with input/output types | Operation (inputs by kind → produced kinds) |
| Import plug-in | Importer |
| `@Visualizer` | Visualizer (`/o/:id`, chosen per kind and remembered) |
| Export plug-in | Exporter |

## Containers

```mermaid
flowchart LR
  browser["Browser"]
  app["soup-app<br/>nginx + Angular, port 4200"]
  engine["soup-engine<br/>Flask API /api/v3 on waitress, port 8080"]
  db["soup-database<br/>Memgraph 3.13.2, ports 7687 and 7444"]
  lab["soup-lab<br/>Memgraph Lab, port 3300"]
  init["volume-init<br/>one-off, then exits"]
  vol[("soup-volume<br/>/soup")]
  pkgs[("soup-installed-packages<br/>/data/soup-packages")]

  browser -->|"pages"| app
  browser -->|"REST /api/v3 and package bundles"| engine
  engine -->|"Bolt"| db
  lab -->|"Bolt"| db
  engine -->|"writes datasets, catalog, preferences"| vol
  db -->|"LOAD CSV"| vol
  engine --- pkgs
  init -.->|"gives the files to the memgraph user"| vol
  init -.-> pkgs
```

Ports, images and volumes are in [[Installation]].

## The core is a mediator

The core knows typed objects, contributions, tools, extension points and events. It does not import
pandas, neo4j, docker or Flask and contains no Cypher, event log, EKG or filter code: all of that is
in packages. `soup-server/tests/test_architecture_boundaries.py` checks it statically, together with
the rules below.

```mermaid
flowchart TB
  subgraph host["soup-server"]
    api["soup/api<br/>Flask blueprints /api/v3"]
    core["soup/core<br/>ImportRouter, OperationRouter,<br/>VisualizerRouter, ExportRouter,<br/>WorkspaceService, PackageManager"]
    bus["EventBus"]
    api --> core
    core --- bus
  end
  subgraph pkgs["soup-packages"]
    tools["tool_memgraph, tool_storage<br/>(tools)"]
    ekg["ekg<br/>(event log, EKG, build steps)"]
    others["csv_ekg, ocel, ekg_views,<br/>ekg_analysis, ekg_class_graph, ..."]
  end
  core -->|"loads, registers contributions"| pkgs
  others -->|"api.py of required packages,<br/>extension points"| ekg
  ekg -->|"declared tools"| tools
  others -->|"declared tools"| tools
```

## Typed objects

Everything in the workspace is an object:

```json
{"id": "...", "name": "order_process", "kind": "ekg", "description": "",
 "created_by": {"type": "importer", "contributor_id": "csv_ekg.csv", "package": "csv_ekg"},
 "parents": [], "created_at": "2026-10-29T17:22:01.413", "meta": {"dataset": "order_process", "...": "..."}}
```

`kind` decides which contributions apply. `parents` is the provenance: an operation's objects list
the objects they were made from, and the workspace shows them under those. `meta` belongs to the
package that created the object. The objects are kept by the `catalog` tool; deleting one asks its
creator to dispose of its data.

## Contributions

| Contribution | Base class (`soup.core.contracts`) | What it does |
|---|---|---|
| Importer | `Importer`: `extensions`, `produces`, `inspect`, `preview`, `import_`, `dispose` | Creates an object from a file. Several importers may accept the same extension: the user chooses. |
| Operation | `Operation`: `inputs` (by kind), `produces`, `fields`, `run`, `dispose` | Takes objects and returns new objects (`ObjectDraft`); the core sets `created_by` and `parents`. |
| Visualizer | `Visualizer`: `accepts`, `element`, `data`, `action` | Shows an object with a Web Component of its package. |
| Exporter | `Exporter`: `accepts`, `extension`, `mime`, `fields`, `export`, optional `applies`, `file_type` | Writes an object to a file. |
| Tool | `Tool`: `name`, `health` | A service other packages use (Memgraph, storage, catalog, preferences). |

The core registers importers, operations, visualizers and exporters as `<package>.<id>` (e.g.
`csv_ekg.csv`): two packages may both have an importer `csv`. Fields (`Field`) describe the forms:
13 types (`text`, `textarea`, `number`, `bool`, `select`, `multiselect`, `column`, `columns`,
`pairs`, `date`, `datetime`, `file`, `items`), validated by the core before a contribution sees
them. Reports are lists of blocks built with `soup.core.contracts.report` (`text`, `markdown`,
`image`, `svg`, `table`, `graph`, `chart`, `keyvalue`, `file`, `error`).

### From a file to an object

```mermaid
flowchart TD
  file["File chosen in /import"] --> importers{"Importers that accept<br/>its extension"}
  importers -->|"the user picks one,<br/>sets its fields"| object[("Typed object<br/>in the workspace")]
  object --> visualizers["Visualizers of its kind<br/>(page /o/:id)"]
  object --> operations["Operations of its kind<br/>(Azioni)"]
  operations --> derived[("Derived object<br/>parents = inputs")]
  derived --> visualizers
  object --> exporters["Exporters of its kind<br/>(Esporta)"]
  exporters --> download["Downloaded file"]
```

## Tools

A package uses only the tools it declares in `requires_tools`; asking for another raises
`ToolNotDeclaredError`. Without a tool the server starts anyway: the services that need it answer
`503` and `/api/v3/health` reports it.

| Tool | Package | |
|---|---|---|
| `memgraph` | `tool_memgraph` | Runs `Query` objects; keeps **one active graph**: `ensure_loaded(state_key, loader)` rebuilds the database only when another state is loaded, `advance(from, to, mutate)` changes the loaded graph in place. |
| `storage` | `tool_storage` | Files by namespace (`space(name)`), `path_for` for `LOAD CSV`. Backends `local` (a folder) and `docker` (the Docker API). |
| `catalog` | `tool_storage` | The objects and their thumbnails. |
| `preferences` | `tool_storage` | Key/value JSON (e.g. the visualizer chosen per kind). |

## Extension points and events

An extension point is opened by a package (`ctx.add_extension_point`) and others contribute to it
(`ctx.contribute(point, item, key=..., order=...)`):

| Point | Owner | Contributions |
|---|---|---|
| `ekg.build_steps` | `ekg` | Steps of the EKG build, by `order`: 100 events, 200 entities, 300 indexes, 400 `:CORR`, 420 OCEL relationships (`ocel`), 450 causal `:DF` (`causal_df`), 500 `:DF`. |
| `ekg.state_providers` | `ekg` | How a derived object (an analysis, an aggregated graph) is applied to the graph of its parent. |
| `ekg.graph_views` | `ekg_views` | The views of **Grafo** (`standard`, `object`, `class`). |
| `ekg.queries` | `ekg_views` | The queries of **Interrogazioni**. |
| `ekg.json_parts` | `ekg_views` | The parts of **JSON del grafo**. |
| `ekg.stats_notices` | `ekg_views` | Notices shown by **Statistiche**. |
| `ekg.analysis_filters` | `ekg_analysis` | The filters of **Nuova analisi**. |

Events go through the `EventBus`: `object.created`, `object.before_delete`, `package.loaded`,
`package.unloaded` (core); `ekg.before_reset`, `ekg.built` (`ekg`); `analysis.before_apply`
(`ekg_analysis`). For example `ekg_class_graph` removes its classes on `ekg.before_reset`.

## Packages

A package is a folder with a manifest (`soup-package.json`), a Python module (`server/`, imported as
`soup_pkg_<name>`) and optionally a frontend (`app/`, built to `app/dist/index.js`). The manifest is
the source of truth: `name`, `version`, `api_version` (contracts `4.0`; `4.1` adds
`Exporter.file_type`), `requires`, `requires_tools`, `provides_tools`, `extension_points`,
`python_dependencies` (checked, never installed).

Rules, checked by the tests:

- a package imports from the host only `soup.core.contracts`;
- it uses another package only through `soup_pkg_<other>.api`, and only if `<other>` is in
  `requires` (loaded first);
- the `app/` part imports only `@soup/sdk`, never host code;
- Cypher travels as a `Query` with parameters, identifiers go through `ident()`.

At startup the `PackageManager` checks every manifest, the `python_dependencies` and the `requires`
(topological order, cycles) before importing any code; a package that fails is reported and does not
stop the others (unless `SOUP_STRICT=true`). At runtime packages can be installed from zips,
enabled, disabled and uninstalled while the server answers other requests (copy-on-write registries).

## The frontend

The Angular host contains no visualizer. It reads `/api/v3/frontend/manifest` (the active packages
with an `app/` part, dependencies first) and imports each bundle with `import()` from
`/api/v3/packages/<name>/app/...`. A visualizer is a custom element that receives `data` and a
`context` (`action`, `openObject`, `notify`, `setThumbnail`, `download`) and talks to the host only
through them or DOM events. `soup_base` provides shared elements (`soup-table`, `soup-chart`,
`soup-graph-view`, `soup-report-view`...).

## The EKG

```mermaid
flowchart LR
  file["CSV or OCEL log"] --> data["EventLogData<br/>(flat or separated)"]
  data --> log["EventLog<br/>normalized names and values"]
  log --> files["/soup/&lt;dataset&gt;/<br/>events CSV, entities CSV,<br/>config, extra files"]
  files --> steps["Build steps (ekg.build_steps)<br/>LOAD CSV, :CORR, :REL, :DF"]
  steps --> db[("Memgraph")]
```

`build_ekg` stages the dataset and builds its graph; the object stores a `graph_key`. Opening an
object calls `ensure_loaded`: if another graph is loaded, or the database is empty because Memgraph
restarted, the graph is rebuilt from the dataset files and the states of the derived objects
(analyses, aggregated graph) are applied from the root down. An importer may stage extra files with
the dataset for its own build step (the OCEL relationships).
