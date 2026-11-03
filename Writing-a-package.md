# Writing a package

This guide builds a complete package, `records`: it imports `.jsonl` files (one JSON record per
line), filters them with an operation, shows them with a visualizer, exports them as CSV and adds a
filter to the EKG analyses. Each part uses only the contracts of the core (`soup.core.contracts`),
the tools declared in the manifest and, for the filter, the `api.py` of the packages listed in
`requires`. See [[Architecture]] for the concepts and [[Package reference]] for the shipped packages.

## 1. Start from `_template`

```sh
cd soup-packages
cp -r _template records                 # the name of the folder is the name of the package
rm records/server/text.py               # the template's importer: replaced below
```

`records/soup-package.json`:

<!-- file: soup-package.json -->
```json
{
  "name": "records",
  "version": "1.0.0",
  "api_version": "4.0",
  "label": "JSON Lines records",
  "description": "Imports .jsonl files, filters, shows and exports their records.",
  "author": "Me",
  "requires": ["tool_storage", "ekg", "ekg_analysis"],
  "requires_tools": ["storage"],
  "provides_tools": [],
  "extension_points": [],
  "python_dependencies": [],
  "server": {"module": "server", "plugin": "plugin:Plugin"},
  "app": {"entry": "dist/index.js"}
}
```

In `records/app/package.json` change `name` to `soup-pkg-records-app` (two npm workspaces cannot
have the same name), then run `npm install` from `soup-packages` to link the new workspace. `ekg`
and `ekg_analysis` are needed only by the filter of step 6: without it, remove them from
`requires`.

## 2. Importer (`server/records.py`)

An importer creates an object: `inspect` proposes a preview and fields, `preview` recomputes the
preview with the chosen options, `import_` returns the `meta` of the object (which already has an
id), `dispose` removes the data when the object is deleted. The file stays in the `records`
namespace of the storage; errors are domain exceptions (`ValidationError` → `400`).

<!-- file: server/records.py -->
```python
from __future__ import annotations

import csv
import io
import json
import uuid
from typing import Any, Mapping

from soup.core.contracts import (
    Exporter,
    Field,
    Importer,
    Inspection,
    NotFoundError,
    ObjectDraft,
    ObjectRef,
    Operation,
    OperationInput,
    Upload,
    ValidationError,
    Visualizer,
    report,
)

KIND = "records.jsonl"
STORAGE = "storage"
NAMESPACE = "records"


def parse(data: bytes) -> list[dict[str, Any]]:
    rows = []
    for number, line in enumerate(data.decode("utf-8").splitlines(), start=1):
        if not line.strip():
            continue
        try:
            value = json.loads(line)
        except json.JSONDecodeError as error:
            raise ValidationError(f"Line {number}: {error.msg}") from error
        if not isinstance(value, dict):
            raise ValidationError(f"Line {number}: a record must be a JSON object")
        rows.append(value)
    return rows


def columns_of(rows: list[dict[str, Any]]) -> list[str]:
    return sorted({key for row in rows for key in row})


def space(tools):
    return tools.get(STORAGE).space(NAMESPACE)


def load(obj: ObjectRef, tools) -> list[dict[str, Any]]:
    name = obj.meta.get("file")
    if not name:
        raise NotFoundError(f"Object '{obj.id}' has no stored file")
    return parse(space(tools).read(str(name)))


def dispose_file(obj: ObjectRef, tools) -> None:
    if obj.meta.get("file"):
        space(tools).delete(str(obj.meta["file"]))


class JsonLinesImporter(Importer):
    id = "jsonl"
    label = "JSON Lines records"
    description = "One JSON record per line."
    extensions = (".jsonl",)
    produces = KIND
    requires_tools = (STORAGE,)

    def inspect(self, upload: Upload, tools) -> Inspection:
        rows = parse(upload.read())
        columns = columns_of(rows)
        first = report.table(columns, [[row.get(column) for column in columns] for row in rows[:10]], title="First records")
        key = Field("key", "Key field", type="select", choices=tuple(columns), default=columns[0] if columns else None)
        return Inspection(preview=(first,), fields=(key,) if columns else ())

    def preview(self, upload: Upload, options: Mapping[str, Any], tools) -> list[dict[str, Any]]:
        return [report.keyvalue({"records": len(parse(upload.read())), "key field": options.get("key")})]

    def import_(self, upload: Upload, obj: ObjectRef, options: Mapping[str, Any], tools) -> dict[str, Any]:
        data = upload.read()
        rows = parse(data)
        name = f"{obj.id}.jsonl"
        space(tools).write(name, data)
        return {"file": name, "count": len(rows), "columns": columns_of(rows), "key": options.get("key")}

    def dispose(self, obj: ObjectRef, tools) -> None:
        dispose_file(obj, tools)
```

## 3. Operation

An operation declares the objects it takes (`inputs`, by kind) and the kinds it produces; `fields`
builds its form (here the choices come from the object), `run` returns one or more `ObjectDraft`.
The core creates the objects with `created_by` = the operation and `parents` = the input objects,
and calls `dispose` when one of them is deleted.

<!-- file: server/records.py -->
```python
class FilterRecords(Operation):
    id = "filter"
    label = "Filter the records"
    description = "Keeps the records whose field has the chosen value."
    group = "Records"
    inputs = (OperationInput("records", (KIND,)),)
    produces = (KIND,)
    requires_tools = (STORAGE,)

    def fields(self, inputs: Mapping[str, ObjectRef], tools) -> list[Field]:
        source = inputs["records"]
        return [
            Field("name", "Name", required=True, default=f"{source.name} filtered"),
            Field("column", "Field", type="select", required=True, choices=tuple(source.meta.get("columns") or ())),
            Field("value", "Value", required=True),
        ]

    def run(self, inputs: Mapping[str, ObjectRef], params: Mapping[str, Any], tools) -> list[ObjectDraft]:
        source = inputs["records"]
        kept = [row for row in load(source, tools) if str(row.get(params["column"])) == params["value"]]
        # The draft has no id yet: the file gets a new name.
        name = f"{uuid.uuid4().hex}.jsonl"
        space(tools).write(name, "\n".join(json.dumps(row) for row in kept).encode("utf-8"))
        meta = {"file": name, "count": len(kept), "columns": columns_of(kept), "key": source.meta.get("key")}
        return [ObjectDraft(params["name"], KIND, meta)]

    def dispose(self, obj: ObjectRef, tools) -> None:
        dispose_file(obj, tools)
```

## 4. Visualizer: server and Web Component

On the server a visualizer gives the tag of its element, the initial `data` and the actions the
element calls with `context.action(name, params)`:

<!-- file: server/records.py -->
```python
PAGE = 50


class RecordsVisualizer(Visualizer):
    id = "table"
    label = "Records"
    accepts = (KIND,)
    element = "soup-pkg-records-table"
    requires_tools = (STORAGE,)

    def data(self, obj: ObjectRef, params: Mapping[str, Any], tools) -> Any:
        rows = load(obj, tools)
        return {"columns": obj.meta.get("columns") or [], "rows": rows[:PAGE], "total": len(rows)}

    def action(self, obj: ObjectRef, name: str, params: Mapping[str, Any], tools) -> Any:
        if name != "page":
            raise NotFoundError(f"Visualizer '{self.id}' has no action '{name}'")
        offset = params.get("offset", 0)
        if isinstance(offset, bool) or not isinstance(offset, int) or offset < 0:
            raise ValidationError("'offset' must be a non-negative integer")
        return {"rows": load(obj, tools)[offset:offset + PAGE]}
```

In the browser (`app/src/index.ts`) it is a custom element that imports only `@soup/sdk`, never host
code: the host sets `data` and `context` before inserting it, and the element talks to the host only
through the `context` (or the equivalent DOM events: `soup-notify`, `soup-thumbnail`...). Text that
comes from the data always goes into `textContent`, never into markup.

<!-- file: app/src/index.ts -->
```ts
import { defineSoupElement, SoupVisualizerElement, VisualizerContext } from '@soup/sdk';

interface RecordsData {
  columns: string[];
  rows: Record<string, unknown>[];
  total: number;
}

export class SoupPkgRecordsTable extends HTMLElement implements SoupVisualizerElement<RecordsData> {
  public data!: RecordsData;
  public context!: VisualizerContext;

  private readonly root = this.attachShadow({ mode: 'open' });
  private rows: Record<string, unknown>[] = [];

  public connectedCallback(): void {
    this.rows = [...this.data.rows];
    this.render();
    // The thumbnail of the workspace: an SVG built from numbers only.
    this.context.setThumbnail(
      `<svg xmlns="http://www.w3.org/2000/svg" width="120" height="60"><text x="10" y="35">${Number(this.data.total)}</text></svg>`
    );
  }

  private render(): void {
    const table = document.createElement('table');
    const head = table.createTHead().insertRow();
    for (const column of this.data.columns) head.insertCell().textContent = column;
    const body = table.createTBody();
    for (const row of this.rows) {
      const line = body.insertRow();
      for (const column of this.data.columns) line.insertCell().textContent = String(row[column] ?? '');
    }
    const more = document.createElement('button');
    more.type = 'button';
    more.textContent = `More records (${this.rows.length} of ${this.data.total})`;
    more.disabled = this.rows.length >= this.data.total;
    more.addEventListener('click', () => void this.next());
    this.root.replaceChildren(table, more);
  }

  private async next(): Promise<void> {
    try {
      const page = await this.context.action<{ rows: Record<string, unknown>[] }>('page', { offset: this.rows.length });
      this.rows.push(...page.rows);
      this.render();
    } catch (error) {
      this.context.notify(error instanceof Error ? error.message : String(error), 'error');
    }
  }
}

defineSoupElement('soup-pkg-records-table', SoupPkgRecordsTable);
```

### The look: design tokens and shared elements

The host defines the design tokens as CSS custom properties on `:root`
(`soup-app/src/styles.scss`). Custom properties cross the shadow DOM, so the styles of an element
can read them; always give the fallback value, so the element looks the same where the host does
not define them (a test in jsdom, another page):

| Tokens | Values (fallbacks) |
|---|---|
| `--soup-space-1` … `--soup-space-7` | `4px`, `8px`, `12px`, `16px`, `24px`, `32px`, `48px` |
| `--soup-radius-sm`, `--soup-radius-md`, `--soup-radius-lg` | `4px`, `8px`, `12px` |
| `--soup-shadow-sm`, `--soup-shadow-md`, `--soup-shadow-lg` | `0 1px 2px rgba(16, 24, 40, 0.06)`, `0 4px 12px rgba(16, 24, 40, 0.1)`, `0 12px 32px rgba(16, 24, 40, 0.18)` |
| `--soup-primary`, `--soup-primary-strong`, `--soup-on-primary`, `--soup-primary-soft` | `#ffac1c` (backgrounds), `#b86e00` (as text or border on white), `#1f1300` (text on the primary), `#fff4e0` |
| `--soup-text`, `--soup-text-muted` | `#212529`, `#5c636a` |
| `--soup-border`, `--soup-border-soft` | `#d0d7de`, `#eaeef2` |
| `--soup-surface`, `--soup-surface-alt` | `#fff`, `#f6f8fa` |
| `--soup-focus` | `#0b5ed7` (the outline of `:focus-visible`) |
| `--soup-notice-bg`, `--soup-notice-border`, `--soup-notice-text` | `#fff8e1`, `#997404`, `#664d03` |
| `--soup-danger-bg`, `--soup-danger-border`, `--soup-danger-text` | `#fdecee`, `#b02a37`, `#842029` |

The colors of text keep a contrast of at least 4.5:1 (AA) on white. For example:

```ts
const CSS = `
  .card { padding: var(--soup-space-4, 16px); border: 1px solid var(--soup-border, #d0d7de); border-radius: var(--soup-radius-md, 8px); }
  .info { color: var(--soup-text-muted, #5c636a); }
  :focus-visible { outline: 2px solid var(--soup-focus, #0b5ed7); outline-offset: 2px; }
`;
```

With `requires: ["soup_base"]` an element can also use the shared elements by tag (their API is in
[[Package reference]]): `<soup-keyvalue variant="tiles">` for the main numbers of a page, and
`<soup-graph-view>` for a graph; a visualizer with its own commands sets `toolbar = 'none'` and
calls `openSearch()`, `setNodeShape()` and `exportSvg()` from its bar, so no command appears twice:

```ts
const graph = document.createElement('soup-graph-view') as SoupGraphViewElement;
graph.toolbar = 'none';                 // or ['search', 'counts'], or the attribute toolbar="search counts"
graph.data = this.data.graph;
search.addEventListener('click', () => graph.openSearch());
```

The types of these elements are copied into the package (as `soup-base.ts` in `ekg_views`): the
code of `soup_base` is never imported.

A query contributed to `ekg.queries` (a `GraphQuery`) runs as soon as it is chosen in
**Interrogazioni** when all its fields are optional or have a `default`; give a default to every
field that can have one (as `limit_fields()` does), and mark `required=True` only what the user has
to type.

## 5. Exporter

<!-- file: server/records.py -->
```python
class RecordsCsv(Exporter):
    id = "csv"
    label = "Records as CSV"
    accepts = (KIND,)
    extension = ".csv"
    mime = "text/csv"
    requires_tools = (STORAGE,)

    def fields(self, obj: ObjectRef, tools) -> list[Field]:
        return [Field("header", "Header", type="bool", default=True)]

    def export(self, obj: ObjectRef, params: Mapping[str, Any], tools) -> bytes:
        out = io.StringIO()
        writer = csv.DictWriter(out, fieldnames=list(obj.meta.get("columns") or []), extrasaction="ignore")
        if params.get("header", True):
            writer.writeheader()
        writer.writerows(load(obj, tools))
        return out.getvalue().encode("utf-8")
```

`extension` and `mime` describe the default file. When they depend on the object (a file downloaded
again as it was imported), the exporter overrides the optional `file_type(obj, params) ->
(extension, mime)` (contracts `"4.1"`; the default returns `(self.extension, self.mime)`). The core
names the file `<object name><extension>` and checks the result: the extension starts with `.` and
has 2-16 letters, digits, `.`, `-` or `_`; the MIME is `type/subtype`. An invalid value never
becomes a file name: the export answers `500` with a message naming the exporter and the package. A
package that overrides `file_type` declares `"api_version": "4.1"`.

## 6. Analysis filter (`server/min_events.py`)

A filter contributed to `ekg.analysis_filters` (the extension point of `ekg_analysis`) becomes a
variant of **Nuova analisi** and a key of the configuration files. The Cypher is fixed text: labels
and types through `ident()`, every value as a parameter (`$entity`, `$minimum`), never an f-string
with the user's input.

<!-- file: server/min_events.py -->
```python
from __future__ import annotations

from typing import Any, Mapping

from soup.core.contracts import Field, ObjectRef, ValidationError
from soup_pkg_ekg.api import Query, ident
from soup_pkg_ekg_analysis.api import AnalysisFilter, FilterContext


class MinEventsFilter(AnalysisFilter):
    key = "minEvents"
    label = "Entities with few events"
    description = "Removes the entities of the chosen type linked to fewer events than the minimum."
    order = 700                       # after the six filters of ekg_analysis (100-600)

    def fields(self, obj: ObjectRef, tools) -> list[Field]:
        return [
            Field("entity", "Entity type", required=True),
            Field("minimum", "Minimum events", type="number", required=True, default=2),
        ]

    def validate(self, spec: Any) -> dict[str, Any]:
        if not isinstance(spec, Mapping) or not str(spec.get("entity") or "").strip():
            raise ValidationError("minEvents: 'entity' is required")
        minimum = spec.get("minimum")
        if isinstance(minimum, bool) or not isinstance(minimum, int) or minimum < 1:
            raise ValidationError("minEvents: 'minimum' must be a positive integer")
        return {"entity": str(spec["entity"]).strip(), "minimum": minimum}

    def to_queries(self, spec: Mapping[str, Any], ctx: FilterContext) -> list[Query]:
        text = f"""
            MATCH (n:{ident("Entity")} {{Type: $entity}})
            OPTIONAL MATCH (e:{ident("Event")})-[:{ident("CORR")}]->(n)
            WITH n, count(e) AS events
            WHERE events < $minimum
            DETACH DELETE n"""
        return [Query(text, {"entity": spec["entity"], "minimum": spec["minimum"]})]
```

## 7. Registration (`server/plugin.py`)

Name, version and dependencies come from the manifest; the plugin only registers the
contributions:

<!-- file: server/plugin.py -->
```python
from __future__ import annotations

from soup.core.contracts import PluginContext, SoupPlugin
from soup_pkg_ekg_analysis.api import ANALYSIS_FILTERS_POINT

from .min_events import MinEventsFilter
from .records import FilterRecords, JsonLinesImporter, RecordsCsv, RecordsVisualizer


class Plugin(SoupPlugin):
    def register(self, ctx: PluginContext) -> None:
        ctx.add_importer(JsonLinesImporter())
        ctx.add_operation(FilterRecords())
        ctx.add_visualizer(RecordsVisualizer())
        ctx.add_exporter(RecordsCsv())
        item = MinEventsFilter()
        ctx.contribute(ANALYSIS_FILTERS_POINT, item, key=item.key, order=item.order)
```

The core registers the contributions as `records.jsonl`, `records.filter`, `records.table` and
`records.csv`. A contribution that asks in `requires_tools` for a tool missing from the manifest,
or a `tools.get(...)` of an undeclared tool, fails with `ToolNotDeclaredError`.

## 8. Test, build, zip and install

```sh
# Python tests in records/tests/ (collected by the pytest.ini of soup-server), with
# tests.fakes (FakeDatabase, in-memory storage): no Docker, no Memgraph
cd soup-server && python -m pytest ../soup-packages/records/tests

cd ../soup-packages
npm run lint && npm test                 # eslint and vitest (jsdom) of */app/test/
npm run build:packages -- records        # type check + esbuild -> records/app/dist/index.js
npm run pack -- records                  # dist/records-1.0.0.zip: manifest, server/, app/dist/
```

Install the zip from **/packages** (**Installa da zip**) or with:

```sh
curl -F file=@dist/records-1.0.0.zip http://localhost:8080/api/v3/packages
```

The server must have `SOUP_ALLOW_PACKAGE_INSTALL=true` (the default of `docker-compose.yaml`). The
package is loaded at once: the importer appears in **/import** for `.jsonl` files, the operation in
the **Azioni** of the `records.jsonl` objects, the visualizer and the exporter on their object page,
the filter among the variants of **Nuova analisi**.

## Layout and manifest

```
soup-packages/<name>/
  soup-package.json      manifest (required)
  server/                Python module of the package
    __init__.py          required
    plugin.py            the SoupPlugin class named in the manifest
    api.py               public API for other packages (optional)
  app/                   frontend (optional)
    package.json         npm workspace with its dependencies (at least @soup/sdk)
    tsconfig.json
    src/index.ts         defines the Web Components of the visualizers
    dist/index.js        bundle made by `npm run build:packages`
```

| Field | Meaning |
|---|---|
| `name` | The package name: a lowercase letter, then lowercase letters, digits and `_`; the folder must have the same name. |
| `version` | A PEP 440 version (e.g. `1.0.0`); an installed package is replaced only by a higher version. |
| `api_version` | The contracts it was written for: `"4.0"`, or `"4.1"` to use `Exporter.file_type`. |
| `label`, `description`, `author` | Shown to the user. |
| `requires` | Packages that must be active before this one (and whose `api.py` it may import). |
| `requires_tools` | The tools it uses. |
| `provides_tools` | The tools it adds with `ctx.add_tool`. |
| `extension_points` | The extension points it opens with `ctx.add_extension_point`. |
| `python_dependencies` | PEP 508 requirements, checked and never installed: a missing library excludes the package (add it to `soup-server/requirements.txt`). |
| `server.module`, `server.plugin` | The Python module (`server`) and the plugin (`"plugin:Plugin"`). |
| `app.entry` | The frontend bundle, inside `app/dist/` (`dist/index.js`). |

## Rules

- From the host, import only `soup.core.contracts`; inside the package use relative imports.
- Use another package only through `soup_pkg_<other>.api`, with `<other>` in `requires`;
  otherwise talk through tools, extension points and events.
- The `app/` part imports only `@soup/sdk`.
- Cypher always travels as a `Query` with parameters; identifiers go through `ident()`; operators
  come from closed lists; `LIMIT` is a parameter.
- Packages are searched in `SOUP_PACKAGES_PATH` (default: `soup-packages/` and the installed
  packages directory); a folder whose name starts with `_` (like `_template`) is never loaded.
