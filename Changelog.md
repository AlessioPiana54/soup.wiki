# Changelog

The 2026 rework of SOUP (Alessio Pianaroli), by area. The original application is by Alessio
Giacché, with Sara Pettinari.

## Plugin architecture (October 2026)

- **Core**: contracts for typed objects, importers, operations, visualizers, exporters and tools;
  the core as a mediator (routers, workspace with provenance, event bus, extension points); no
  pandas, neo4j, docker, Flask or Cypher in the core.
- **Packages**: manifests (`soup-package.json`), discovery, dependency order, checks before any
  code is imported, installation of zips at runtime, enable, disable, uninstall, orphaned data.
- **API**: `/api/v3`, the only API of the application ([[API v3]]).
- **Frontend**: new host pages (`/welcome`, `/import`, `/workspace`, `/o/:id`, `/packages`);
  visualizers as Web Components of the packages, loaded at runtime with `@soup/sdk`.
- **Packages shipped**: `tool_memgraph`, `tool_storage`, `soup_base`, `text`, `csv_table`, `ekg`,
  `csv_ekg`, `causal_df`, `ekg_views`, `ekg_analysis`, `ekg_class_graph`, `ocel`
  ([[Package reference]]).

## Final improvements

### Backend without access to Docker

- `docker-compose.yaml`: the backend no longer mounts the Docker socket; it mounts `soup-volume` on
  `/soup` like Memgraph and uses the `local` storage (`SOUP_STORAGE_KIND=local`,
  `SOUP_LOCAL_STORAGE_ROOT=/soup`).
- `soup-server/Dockerfile`: the backend runs as user `soup` with the UID/GID of the `memgraph` user
  of the Memgraph image (101/103).
- New one-off service `volume-init`: gives the files of the volumes with another owner to
  `memgraph`; it removes and moves nothing. Existing volumes keep working.
- The `docker` storage stays available with `SOUP_STORAGE_KIND=docker`, no longer the default of
  compose.

### Frontend unit tests on Vitest

- `soup-app`: from Karma and Jasmine to the `@angular/build:unit-test` builder with Vitest and
  jsdom; the same 54 tests; Karma and Jasmine removed from the dependencies (and with them the
  deprecation warnings of the Docker build).

### Graph layout

- `soup_base`: `dagre-d3` replaced by `@dagrejs/dagre` 3.1.1 for the layout and d3 for the drawing,
  with the same SVG, styles, colors, arrows, zoom, selection and export; the `d3-color` override
  removed, `npm audit` at zero. Compared with the old layout, version 3 gave fewer edge crossings on
  the densest graphs.

### Typing

- `mypy --strict` at zero messages also on the `server/` part of every package (annotations, casts
  and protocols only).

### pandas and numpy

- pandas 2.2.3 and numpy 2.2.6 (the last numpy for Python 3.10). The canonical CSVs, the
  configurations and the graphs built from the test fixtures, `order_process.csv` and an OCEL log
  were checked identical before and after.

### OCEL relationships in the EKG

- The qualifier of an event-object relationship becomes the property `qualifier` of its `:CORR`;
  the object-object relationships become `(:Entity)-[:REL {qualifier}]->(:Entity)`.
- A build step contributed by `ocel` to `ekg.build_steps` (order 420) reads two files staged with
  the dataset (generic `extra_files` of `build_ekg`), at the first build and at every rebuild. A CSV
  is built as before.
- `ekg_views`: the view **Grafo degli oggetti**, the JSON part `REL relationships`, the query
  **Qualifier delle relazioni** and the extension point `ekg.stats_notices`.
- EKGs imported from OCEL before this change get the relationships when the file is imported again
  (or decomposed again); their statistics say so.

### Continuous integration

- `.github/workflows/ci.yml`: backend on Python 3.10 and 3.12, packages, frontend with the
  end-to-end tests, the smoke tests on Memgraph and the build of the images, on every push and pull
  request ([[Testing and CI]]).
- The unit tests of the packages resolve `@soup/sdk` to its sources, so they pass on a fresh
  checkout before any build.

### Interface, immediate queries, Python environment and lint without warnings

- **Layout**: design tokens (`--soup-*`: spaces 4-48, radii, shadows, colors, primary `#ffac1c`)
  in `soup-app/src/styles.scss`, read also by the packages with fallback values; the same width and
  margins on every page; the footer at the bottom of the page instead of over the content, with the
  current year; responsive down to 390 px; visible keyboard focus and AA contrast.
- **Object page**: **Esporta** in the header; the **Azioni** panel as cards by group (name,
  description, kind produced, icon) with the form in a side panel (`soup-side-panel`: Esc, focus
  kept inside and given back to the card), errors above the fields and the waiting state on
  **Esegui**.
- **Nuova analisi**: filters as numbered cards with a readable summary, **Aggiungi filtro** with the
  list of the filters and their description, and the notice when the order of application differs
  from the order of the cards (only for a field with a help text).
- **Graph**: `<soup-graph-view>` gets the property `toolbar` (`'full'`, `'none'` or a list of
  commands) and `openSearch()`; **Grafo** and **Grafo aggregato** have one bar, grouped; the graph
  is fitted and centered in an area that follows the window (at least 420 px); edge labels on a
  light rounded box, also in the SVG export.
- **Statistics and tables**: `<soup-keyvalue variant="tiles">` for the main numbers, cards in a
  grid, tables with a sticky header, alternate rows, numbers right-aligned and keyboard sorting;
  the same notices everywhere. Workspace, Import and Packages with uniform rows and cards, named
  action buttons and an empty workspace that links to Import.
- **Immediate queries**: in **Interrogazioni** a query whose fields are all optional or have a
  default runs as soon as it is chosen; results kept for the page by query and values; **Esegui**
  runs again; a superseded answer is dropped.
- **Python environment**: `soup-server/.venv` as the environment of the project, prepared by
  `npm run setup:server` (`soup-server/scripts/setup_venv.py`); the e2e tests use it by themselves
  (`SOUP_PYTHON` chooses another one). `app.py` and the e2e backend check at startup that Flask,
  Werkzeug, pandas and numpy have the versions of `requirements.txt` (`soup/startup/
  requirements_check.py`) and stop with a clear message otherwise
  (`SOUP_SKIP_REQUIREMENTS_CHECK=1` skips it).
- **Lint without warnings**: `npm run lint` of `soup-packages` and `soup-app` with
  `--max-warnings=0`.
- **Security for local use**: every port of `docker-compose.yaml` on `127.0.0.1`; CORS only for
  the origins of the app (`SOUP_CORS_ORIGINS`); the header `X-Soup-Client: 1` required on the
  requests that change data (added by an Angular interceptor) and their `Origin` checked, `403`
  otherwise; the unused `/api/` proxy of nginx and `environment.prod.ts` removed ([[Security]]).

### Documentation

- New README and this wiki; MIT license with the copyright of the 2026 changes added next to the
  original one.
- A shorter README: the details moved to these pages.

## Credits

- **Original author:** Alessio Giacché.
- **Contributors:** Sara Pettinari; research activities with Lorenzo Rossi.
- **Plugin architecture, package system and v3 API by Alessio Pianaroli (2026):**
  - the core as a mediator of typed objects, contributions, tools, extension points and events;
  - the package system: manifests, loading, runtime installation from zips, frontends as Web
    Components with `@soup/sdk`;
  - the `/api/v3` HTTP API and the new host pages (import, workspace, object page, packages);
  - the EKG, OCEL, analysis, views and aggregated-graph packages, with the relationships of OCEL
    2.0 in the graph;
  - the backend without access to Docker, the test suites and the continuous integration.

The original project is [soup-ocpm/soup](https://github.com/soup-ocpm/soup).
