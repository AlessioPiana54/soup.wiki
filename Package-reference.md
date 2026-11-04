# Package reference

The packages shipped in `soup-packages/`, all active by default. Ids are `<package>.<id>`; the labels
are those of the (Italian) interface. More details are in each package's code and in
[`soup-packages/README.md`](https://github.com/AlessioPiana54/soup/blob/master/soup-packages/README.md).

| Kind | Made by | Meaning |
|---|---|---|
| `text` | `text` | A text file kept as it is. |
| `table` | `csv_table` | A CSV table. |
| `report` | several | A list of blocks (tables, charts, text...), shown by `soup_base`. |
| `ekg` | `csv_ekg`, `ocel`, `ekg_analysis` | An EKG on Memgraph: a dataset, or an analysis derived from one. |
| `ekg_class` | `ekg_class_graph` | The aggregated graph of an EKG. |
| `ocel_tables` | `ocel` | The tables of an OCEL 2.0 log. |

## The packages at a glance

| Package | Importers | Operations | Visualizers | Exporters | Tools, extension points, events |
|---|---|---|---|---|---|
| `tool_memgraph` | | | | | tool `memgraph` |
| `tool_storage` | | | | | tools `storage`, `catalog`, `preferences` |
| `soup_base` | | | Report | Report in JSON | shared elements (`soup-table`, `soup-chart`, `soup-graph-view`...) |
| `text` | Testo (`.txt`, `.md`, `.log`) | | Testo | File originale | |
| `csv_table` | CSV come tabella (`.csv`, `.tsv`) | Distribuzione di una colonna | Tabella CSV, Profilo colonne | CSV | |
| `ekg` | | Carica in Memgraph | | | points `ekg.build_steps`, `ekg.state_providers`; events `ekg.before_reset`, `ekg.built` |
| `csv_ekg` | CSV come event log (EKG su Memgraph) | Converti in EKG | | | |
| `causal_df` | | | | | build step of the causal `:DF` (order 450) |
| `ekg_views` | | | Grafo, Statistiche, Interrogazioni | JSON del grafo | points `ekg.graph_views`, `ekg.queries`, `ekg.json_parts`, `ekg.stats_notices` |
| `ekg_analysis` | | Nuova analisi, Importa configurazione di analisi, Esempio di configurazione | Indicatori di processo | Configurazione dell'analisi | point `ekg.analysis_filters` (six filters); event `analysis.before_apply` |
| `ekg_class_graph` | | Costruisci grafo aggregato | Grafo aggregato, Statistiche del grafo aggregato | | |
| `ocel` | OCEL 2.0 come tabelle, OCEL 2.0 come EKG su Memgraph | Scomponi in EKG | Tabelle OCEL, Riepilogo OCEL | OCEL 2.0 JSON | build step of the qualifiers and `:REL` (order 420) |

## tool_memgraph

Tool `memgraph`: runs `Query` objects (Cypher with parameters) through the neo4j driver and keeps
the **active graph**: Memgraph holds one graph at a time; `ensure_loaded(state_key, loader,
force=False)` rebuilds it only when another state is loaded or the database is empty,
`is_loaded(state_key)` says whether that graph is still there, `advance(from, to, mutate)` changes the
loaded graph in place (analyses) and refuses an empty database, `current_state()`, `clear()`,
`invalidate()`. Its `api.py` exports
`Query`, `ident` (quotes an identifier), `GraphDatabase`, `MemgraphTool`, `Run`, `Loader`.
Python dependency: `neo4j`. Variables: `MEMGRAPH_HOST` (`memgraph`), `MEMGRAPH_PORT` (`7687`).

## tool_storage

Tools `storage`, `catalog`, `preferences`, all on one backend chosen by `SOUP_STORAGE_KIND`:
`local` (files under `SOUP_LOCAL_STORAGE_ROOT`, default `/soup`; the default of
`docker-compose.yaml`) or `docker` (files written into the container `SOUP_CONTAINER_NAME`, default
`soup-database`, through the Docker API; the default when the variable is absent).

- `storage`: `space(namespace)` with `read`, `write`, `exists`, `delete`, `list` and `subspace`;
  `path_for(namespace, name)` (the path Memgraph reads with `LOAD CSV`); `delete_space`;
  `namespaces()`. Names `""`, `..`, with separators or starting with `_` are refused.
- `catalog`: the objects (`_catalog/objects/<id>.json`) and their thumbnails
  (`_catalog/thumbnails/<id>.svg`), `children(id)`.
- `preferences`: JSON values by key (`_catalog/preferences.json`).

Python dependency: `docker>=7` (only the `docker` backend imports it).

## soup_base

Visualizer **Report** (`soup_base.report`, kind `report`) and exporter **Report in JSON**
(`soup_base.json`). Server side, `ParsedCache` (`soup_pkg_soup_base.api`): an LRU cache by object
id, limited by number of objects and size, used by `text`, `csv_table` and `ocel`. Frontend: the
shared elements `soup-text`, `soup-markdown`, `soup-image`, `soup-table`, `soup-chart`,
`soup-keyvalue`, `soup-file-link`, `soup-error`, `soup-report-view` and `soup-graph-view` (the graph
drawn with `@dagrejs/dagre` 3.1.1 and d3: zoom, pan, search, selection, SVG export). A package that
uses them requires `soup_base`. Their full API is in `soup-packages/soup_base/README.md`; what a
visualizer uses most:

| Element | Property, attribute or method | |
|---|---|---|
| `<soup-graph-view>` | `toolbar` | The commands of its own bar: `'full'` (default: node shape, relationships, search, SVG export, counts), `'none'` (no bar: the visualizer draws its own) or a list among `'shape'`, `'relationships'`, `'search'`, `'export'`, `'counts'` (always in the order of the bar). The attribute `toolbar` takes `full`, `none` or the names separated by spaces or commas; the property wins over it. |
| | `openSearch(open?)` | Opens (`true`) or closes (`false`) the search panel; without argument toggles it. For a bar of the visualizer (`toolbar = 'none'`). |
| | `searchVisible`, `toolbarCommands()` | Whether the search panel is open; the commands the bar shows. |
| | `setNodeShape(shape)`, `exportSvg()`, `downloadSvg(filename?)` | Node shape (`'rect'` or `'circle'`), the drawing as SVG text, the SVG saved as a file. |
| | `--soup-graph-height` | CSS variable: the height of the drawing (default `clamp(420px, calc(100dvh - 300px), 900px)`, `420px` below 768 px). |
| `<soup-keyvalue>` | `variant="tiles"` | Every pair as a stat tile (the value large, the key under it, in a grid): the main numbers of a page. Without it, a list of pairs. |
| `<soup-table>` | | Sticky header, alternate rows, numbers right-aligned, headers sortable with the keyboard. |

**Grafo** and **Grafo aggregato** set `toolbar = 'none'` and draw one bar of their own, so no command
appears twice.

## text

Requires `soup_base`, `tool_storage`; tool `storage`; contracts `4.1`.

| Contribution | Id | |
|---|---|---|
| Importer **Testo** | `text.text` | `.txt`, `.md`, `.log` → `text`; the file stays in the `text` namespace; meta: size, lines, encoding (UTF-8, else Latin-1), extension. |
| Visualizer **Testo** | `text.text` | Blocks of lines (action `lines` `{from, count}`), search in the whole file (`search` `{query}`); Markdown rendered for `.md`. |
| Exporter **File originale** | `text.original` | The file, with its own extension and MIME. |

Variables: `SOUP_TEXT_CACHE_OBJECTS` (`8`), `SOUP_TEXT_CACHE_MB` (`200`).

## csv_table

Requires `soup_base`, `tool_storage`; tool `storage`; contracts `4.1`.

| Contribution | Id | |
|---|---|---|
| Importer **CSV come tabella** | `csv_table.csv` | `.csv`, `.tsv` → `table`; fields **Separatore** (`comma`, `semicolon`, `tab`) and **Intestazione presente**, proposed by `csv.Sniffer`. |
| Visualizer **Tabella CSV** | `csv_table.table` | Remote paging (action `page` `{offset, limit, sort, filter, search}`). |
| Visualizer **Profilo colonne** | `csv_table.profile` | Distinct values, empty cells, examples, the distribution of a column. |
| Operation **Distribuzione di una colonna** | `csv_table.distribution` | `table` → `report` (bar chart and table). |
| Exporter **CSV** | `csv_table.csv` | With separator and header; `.tsv` with the tab. |

Variables: `SOUP_CSV_TABLE_CACHE_OBJECTS` (`8`), `SOUP_CSV_TABLE_CACHE_MB` (`200`).

## ekg

Requires `tool_memgraph`, `tool_storage`; tools `memgraph`, `storage`, `catalog`; Python
dependencies `pandas>=2.2`, `numpy>=2`. Server only.

- The event log: `EventLogData` (flat, or separated in events, objects and event-objects),
  `ColumnMapping`, `EventLog` (names and values normalized, milliseconds with a comma fixed,
  multi-valued entity cells split on `,`), the canonical CSVs.
- `build_ekg(obj, data, mapping, tools, ..., extra_files=None)`: stages the dataset
  (`/soup/<dataset>/`) and builds its graph; `ensure_loaded`, `derive_state`, `dispose`,
  `root_of`, `DatasetRepository`.
- Operation **Carica in Memgraph** (`ekg.load`, field **Ricostruisci comunque**).
- At startup it adds to the catalog the datasets on the volume that have no object.

| Extension point | Contract |
|---|---|
| `ekg.build_steps` | `EkgBuildStep` (`key`, `order`, `phase`, `applies(ctx)`, `execute(ctx, db)`). Own steps: 100 events, 200 entities, 300 indexes, 400 `:CORR`, 500 `:DF`. `ctx.extra_files` gives the extra files of the dataset with their `LOAD CSV` path. |
| `ekg.state_providers` | `StateProvider` (`key`, `apply(spec, db)`): how a derived object is applied to its parent's graph. |

Events: `ekg.before_reset` `{object, active, reason}` before the graph is emptied or rebuilt;
`ekg.built` `{object, graph_key, dataset, counts}` after a build.

## csv_ekg

Requires `ekg`, `soup_base`, `csv_table`; tools `memgraph`, `storage`; Python dependencies
`pandas>=2.2`, `numpy>=2`.

| Contribution | Id | |
|---|---|---|
| Importer **CSV come event log (EKG su Memgraph)** | `csv_ekg.csv` | `.csv` → `ekg`; fields ID evento, Timestamp, Attività, Colonne entità, Colonne valore, Coppie trigger/target, Salva i tempi delle fasi (see [[User guide]]); with two or more entity columns the preview draws their multiplicities. |
| Operation **Converti in EKG** | `csv_ekg.to_ekg` | `table` → `ekg`, the same mapping on an imported table. |

## causal_df

Requires `ekg`. Contributes to `ekg.build_steps` the step `causal_directly_follows` (order 450): for
each trigger/target pair of the import it creates the causal `:DF` and marks both types as handled,
so the `:DF` step (500) skips them.

## ekg_views

Requires `ekg`, `soup_base`; tools `memgraph`, `storage`.

| Contribution | Id | |
|---|---|---|
| Visualizer **Grafo** | `ekg_views.graph` | Views of `ekg.graph_views`; actions `graph` `{view, limit, relations}`, `search` `{view, text, kind, offset, relations, label?}`, `node` `{view, id}`. |
| Visualizer **Statistiche** | `ekg_views.stats` | Counts, time range, activities, entity types with empty values, columns with their role, composition and build times; notices of `ekg.stats_notices`. |
| Visualizer **Interrogazioni** | `ekg_views.queries` | The queries of `ekg.queries`, by group; action `query` `{key, params}`. A query runs as soon as it is chosen when its form is valid with the defaults; the results stay in memory for the page (see below). |
| Exporter **JSON del grafo** | `ekg_views.json` | The parts of `ekg.json_parts` chosen in **Contenuto**. |

| Extension point | Contract | Own contributions |
|---|---|---|
| `ekg.graph_views` | `GraphView`; base `EdgeListGraphView` | `standard` (`:DF`, `:CORR`), `object` (`:REL`, `:CORR`) |
| `ekg.queries` | `GraphQuery`; bases `CountQuery`, `NodeListQuery`, `RelationshipListQuery` | 21 queries (groups Nodi, Relazioni, Conteggi, Attività, Entità, Tempo, Grafo) |
| `ekg.json_parts` | `JsonPart`; bases `NodesPart`, `RelationshipsPart`, `RelPart` | Event nodes, Entity nodes, CORR, DF and REL relationships |
| `ekg.stats_notices` | `StatsNotice` (`notice(obj, tools)`) | |

Every query, view and part declares the kinds it applies to (`ekg`, and `ekg_class` whose graph
contains the parent's EKG). Variable: `SOUP_EKG_VIEWS_MAX_LIMIT` (`2000`), the maximum number of
graph elements drawn. Smoke test on a real Memgraph: `ekg_views/tests/memgraph_smoke.py`.

**Immediate queries.** The rule comes only from the `fields` of a `GraphQuery`: a query whose
fields are all optional or have a `default` (or that has no field) runs as soon as it is chosen in
**Interrogazioni**; one with a field `required=True` and no `default` waits for **Esegui**. The
fields of `limit_fields()` (`limit` "Righe", default 100, and `offset` "Dalla riga", default 0) keep
a query immediate; `Field("type", "Tipo di entità", required=True)` makes it wait. In the frontend
the rule is `canRunAtOnce(query)` (`ekg_views/app/src/queries.ts`); results are kept by query and
values (`resultKey`), and **Esegui** always asks again.

## ekg_analysis

Requires `ekg`, `ekg_views`, `soup_base`; tools `memgraph`, `storage`, `catalog`.

| Contribution | Id | |
|---|---|---|
| Operation **Nuova analisi** | `ekg_analysis.new` | `ekg` → derived `ekg`; fields Nome dell'analisi, Descrizione, Filtri. Saved as `Analyses/<name>.json` of the dataset. |
| Operation **Importa configurazione di analisi** | `ekg_analysis.import` | The same from a JSON file. |
| Operation **Esempio di configurazione** | `ekg_analysis.example` | `ekg` → `report` with an example configuration for this graph. |
| Visualizer **Indicatori di processo** | `ekg_analysis.insights` | Activity frequency, trace durations, activity occurrences, variants. |
| Exporter **Configurazione dell'analisi** | `ekg_analysis.config` | The configuration of an analysis. |

Extension point `ekg.analysis_filters` (`AnalysisFilter`: `key`, `label`, `order`, `fields`,
`validate`, `to_queries`) with six filters: `timestamp` (100), `performance` (200),
`includeActivities` (300), `excludeActivities` (400), `frequence` (500), `variant` (600). Event
`analysis.before_apply` before the filters change the graph. Smoke test:
`ekg_analysis/tests/memgraph_smoke.py`.

## ekg_class_graph

Requires `ekg`, `ekg_views`, `soup_base`; tool `memgraph`.

| Contribution | Id | |
|---|---|---|
| Operation **Costruisci grafo aggregato** | `ekg_class_graph.build` | `ekg` → `ekg_class`; fields Nome, Tipi di entità. `:Class` nodes per combination of entity values, `:OBSERVED`, `:DF_C`. |
| Visualizer **Grafo aggregato** | `ekg_class_graph.graph` | The view `class` first, then the standard ones. |
| Visualizer **Statistiche del grafo aggregato** | `ekg_class_graph.stats` | Counts of classes, `:OBSERVED` and `:DF_C`, the entity types, the composition and the times of the build phases. |

It contributes the view `class`, queries (group "Grafo aggregato") and JSON parts (Class nodes, OBS
and DF_C relationships) for `ekg_class`, a state provider, and subscribes to `ekg.before_reset` and
`analysis.before_apply`.

## ocel

Requires `soup_base`, `ekg`, `ekg_views`, `tool_storage`; tools `memgraph`, `storage`; contracts
`4.1`.

| Contribution | Id | |
|---|---|---|
| Importer **OCEL 2.0 come tabelle** | `ocel.tables` | `.json`, `.jsonocel` → `ocel_tables`; the tables in the `ocel` namespace; no Memgraph. |
| Importer **OCEL 2.0 come EKG su Memgraph** | `ocel.ekg` | `.json`, `.jsonocel` → `ekg`; qualifiers on `:CORR`, object-object relationships as `:REL`. |
| Visualizer **Tabelle OCEL** | `ocel.tables` | Events, objects, event-object and object-object relationships, paged on the server. |
| Visualizer **Riepilogo OCEL** | `ocel.summary` | Counts and events per type. |
| Operation **Scomponi in EKG** | `ocel.to_ekg` | `ocel_tables` → `ekg`, child of the tables. |
| Exporter **OCEL 2.0 JSON** | `ocel.json` | The log, with the extension of the imported file. |

It contributes to `ekg.build_steps` the step `ocel_relationships` (order 420, after the `:CORR` and
before the `:DF`), which reads `ocel_qualifiers.csv` and `ocel_o2o.csv` staged with the dataset,
and to `ekg.stats_notices` the notice for the EKGs imported before. Variables:
`SOUP_OCEL_CACHE_OBJECTS` (`8`), `SOUP_OCEL_CACHE_MB` (`200`).

## Environment variables

Every variable of the application, with who reads it.

| Variable | Default | Read by | Meaning |
|---|---|---|---|
| `SOUP_PACKAGES` | absent: every package found | host | Comma-separated packages to activate at startup (empty: none). |
| `SOUP_PACKAGES_PATH` | `soup-packages/` + installed dir | host | Folders where packages are searched (`os.pathsep`-separated). |
| `SOUP_INSTALLED_PACKAGES_DIR` | `soup-server/instance/packages` (image: `/data/soup-packages`) | host | Where installed zips are extracted and the enabled/disabled state is kept. |
| `SOUP_ALLOW_PACKAGE_INSTALL` | `false` (`true` in `docker-compose.yaml`) | host | Allows installing and uninstalling packages at runtime. |
| `SOUP_STRICT` | `false` | host | A package that fails to load stops the startup. |
| `SOUP_MAX_UPLOAD_MB` | `200` | host | Maximum request body of `/api/v3` (413 above). |
| `SOUP_CORS_ORIGINS` | `http://localhost:4200,http://127.0.0.1:4200` | host | The origins of the app, comma-separated: the only pages a browser lets call the API, and the only `Origin` a request that changes data may have. |
| `SOUP_DEBUG` | `false` | `app.py` only | `1` or `true`: Flask debug mode. |
| `SOUP_SKIP_REQUIREMENTS_CHECK` | absent | `app.py`, `tests/e2e_server.py` | `1`: start even if Flask, Werkzeug, pandas or numpy do not have the versions of `requirements.txt`. |
| `SOUP_PYTHON` | absent | `soup-app/playwright.config.ts` | The Python of the e2e backend (default: `soup-server/.venv`, else `python`). |
| `MEMGRAPH_HOST`, `MEMGRAPH_PORT` | `memgraph`, `7687` | `tool_memgraph` | Memgraph connection. |
| `SOUP_STORAGE_KIND` | `docker` (`local` in `docker-compose.yaml`) | `tool_storage` | `local`: files under `SOUP_LOCAL_STORAGE_ROOT`; `docker`: files written into the Memgraph container through the Docker API. |
| `SOUP_LOCAL_STORAGE_ROOT` | `/soup` | `tool_storage` | Root of the `local` storage, the same path Memgraph reads with `LOAD CSV`. |
| `SOUP_CONTAINER_NAME` | `soup-database` | `tool_storage` | Container of the `docker` storage. |
| `SOUP_EKG_VIEWS_MAX_LIMIT` | `2000` | `ekg_views` | Maximum number of graph elements drawn. |
| `SOUP_TEXT_CACHE_OBJECTS`, `SOUP_TEXT_CACHE_MB` | `8`, `200` | `text` | In-memory cache of the decoded files. |
| `SOUP_CSV_TABLE_CACHE_OBJECTS`, `SOUP_CSV_TABLE_CACHE_MB` | `8`, `200` | `csv_table` | In-memory cache of the parsed tables. |
| `SOUP_OCEL_CACHE_OBJECTS`, `SOUP_OCEL_CACHE_MB` | `8`, `200` | `ocel` | In-memory cache of the tables of the OCEL logs. |
