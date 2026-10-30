# User guide

The interface is in Italian: the labels below are the ones it shows. The examples use
`order_process.csv` (in `soup-app/public/help/`) and the OCEL 2.0 log `orders.json` (in
`soup-packages/ocel/tests/fixtures/`).

## The pages

| Page | |
|---|---|
| `/welcome` | The state of the tools (Memgraph, storage, catalog, preferences). |
| `/import` | Import a file. |
| `/workspace` | Every object, with its provenance. |
| `/o/:id` | One object: visualizers, actions, exports. |
| `/packages` | The packages: install, enable, disable, remove. |

## Importing a file

`/import` has four steps: **1. File** (drag a file or click to choose it), **2. Importer** (the
importers that accept the extension: when there are several, you choose), **3. Anteprima e opzioni**
(the preview and the fields of the importer; the preview is recomputed when the fields change) and
**4. Nome e descrizione** (the name of the object, with a warning when another object already has
it, and an optional description). The new object opens in `/o/:id`.

### A CSV as an event log

Importer **CSV come event log (EKG su Memgraph)** (`csv_ekg.csv`, `.csv` files, produces an `ekg`
object). Its fields, with the columns of the file as choices:

| Field | Type | |
|---|---|---|
| **ID evento** | column, required | The event id. |
| **Timestamp** | column, required | The time of the event (see the formats in the README). |
| **Attività** | column, required | The activity. |
| **Colonne entità** | columns | Become `:Entity` nodes linked to the events with `:CORR` and `:DF`. A cell may hold several entities separated by commas. With at least two, the preview shows the diagram of their multiplicities. |
| **Colonne valore** | columns | Stay properties of the `:Event` nodes. |
| **Coppie trigger/target** | pairs of columns | Pairs of entity columns for the causal `:DF` (package `causal_df`). |
| **Salva i tempi delle fasi** | yes/no | Records the start and end of every build phase in the configuration (shown by Statistiche). |

The three standard roles must be three different columns. For `order_process.csv`:

| Field | Value |
|---|---|
| ID evento | `EventID` |
| Timestamp | `Timestamp` |
| Attività | `Activity` |
| Colonne entità | `Order`, `SupplierOrder`, `Item`, `Invoice`, `Payment`, `Tray` |
| Colonne valore | `Actor` |

Names and values are normalized: spaces become `_` (the activity `Create Order` becomes
`Create_Order`). The importer saves the dataset (canonical CSVs and configuration in
`/soup/<name>/`) and builds its graph on Memgraph.

### A CSV as a table

Importer **CSV come tabella** (`csv_table.csv`, `.csv` and `.tsv`, produces a `table` object):
fields **Separatore** (virgola, punto e virgola, tabulazione) and **Intestazione presente**. A table
does not touch Memgraph: it has the visualizers **Tabella CSV** and **Profilo colonne**, the
operation **Distribuzione di una colonna** (a report with the most frequent values) and **Converti
in EKG**, which asks the same mapping as the CSV event-log importer and creates an `ekg` child of
the table.

### An OCEL 2.0 log

Two importers accept `.json` and `.jsonocel`; neither has fields:

- **OCEL 2.0 come tabelle** (`ocel.tables`, kind `ocel_tables`): the tables of the log (events,
  objects, event-object and object-object relationships with their qualifier, object attributes) in
  the storage; visualizers **Tabelle OCEL** and **Riepilogo OCEL**, exporter **OCEL 2.0 JSON**, and
  the operation **Scomponi in EKG**.
- **OCEL 2.0 come EKG su Memgraph** (`ocel.ekg`, kind `ekg`): the event id, time and type become
  event id, timestamp and activity; every object type becomes an entity type; the event attributes
  become `:Event` properties. The qualifier of an event-object relationship becomes the property
  `qualifier` of its `:CORR`; every object-object relationship becomes
  `(:Entity)-[:REL {qualifier}]->(:Entity)`.

A file that does not follow OCEL 2.0 is refused with the place and the reason, e.g. `Not a valid
OCEL 2.0 JSON file: events[2].time: 'ieri' is not an ISO 8601 date and time`.

### Plain text

Importer **Testo** (`text.text`, `.txt`, `.md`, `.log`): the visualizer **Testo** (Markdown rendered
for `.md`) with search, and the exporter **File originale**.

## The workspace

`/workspace` shows the objects as a tree of provenance: an object made by an operation is under the
objects it was made from. You can search by name or description, filter by kind and by package,
rename and describe an object, and delete it. Deleting asks for confirmation; an object with derived
objects is deleted only together with them (the confirmation offers it). When the package that
created an object is not active, its data cannot be removed: the confirmation offers to remove the
object from the catalog only. The objects of a disabled or uninstalled package stay in the
workspace, which shows their package as disabled or missing.

## The object page

`/o/:id` shows the name, kind, package and provenance of the object, then:

- **Visualizzatore**: the visualizers of the kind. The one chosen last for a kind is remembered
  (preference `visualizer.<kind>`). The first time an object is drawn, its thumbnail is saved for
  the workspace.
- **Azioni**: the operations of the kind, grouped (EKG, Analisi, Tabelle); each opens its form.
- **Esporta**: the exporters of the kind, with their options; the file is downloaded.

The first object page ever opened shows a short hint (once).

### The EKG visualizers

- **Grafo**: the graph with a view, a limit (200 at first, at most `SOUP_EKG_VIEWS_MAX_LIMIT`), the
  relationship types and the shape of the nodes (rectangles or circles). Views: **Grafo standard**
  (`:DF` between events, and `:CORR` towards the entities when enabled) and **Grafo degli oggetti**
  (`:REL` between entities, one color per qualifier, and `:CORR` with their qualifier; empty for a
  graph without `:REL`). **Cerca** searches nodes and edges page by page; clicking a node shows its
  properties; hovering an edge in the results highlights its nodes; **Esporta SVG** saves the
  drawing.
- **Statistiche**: counts of events, entities, `:CORR`, `:DF`; first and last timestamp; distinct
  activities; entity types with the number of events with an empty, `null` or `"nan"` value; the
  columns of the CSV with their role; the composition of the graph and, when saved, the times of the
  build phases. Notices (e.g. for an OCEL EKG imported before its relationships entered the graph)
  appear above.
- **Interrogazioni**: 21 ready-made queries in groups (Nodi, Relazioni, Conteggi, Attività, Entità,
  Tempo, Grafo), each with its fields, e.g. the events of an activity, the `:DF` of an entity type,
  **Qualifier delle relazioni** (the `:REL` and `:CORR` per qualifier).
- **Indicatori di processo**: the frequency of the activities (with a minimum number of events)
  and, per entity type, the average duration of the traces, the occurrences of the activities and
  the variants with their occurrences and average duration.

## Analyses and filters

**Nuova analisi** (group Analisi, on an `ekg` object) creates a derived `ekg` object: the graph of
its parent with filters applied. Fields: **Nome dell'analisi** (also the name of its file in
`Analyses/` of the dataset: unique), **Descrizione**, **Filtri** (a list: add each filter as a tile
and fill its fields). The filters are applied in this order, whatever the order of the list:

| Order | Filter | Key in the configuration | Fields | Effect |
|---|---|---|---|---|
| 100 | Intervallo temporale | `timestamp` | Dal, Al | Removes the pairs of consecutive events (`:DF`) both outside the interval. |
| 200 | Durata delle tracce | `performance` | Tipo di entità, Operatore, Secondi | Removes the events of the entities whose trace duration satisfies the condition. |
| 300 | Solo queste attività | `includeActivities` | Attività | Keeps only the events of these activities, linking their predecessors and successors. |
| 400 | Senza queste attività | `excludeActivities` | Attività | Removes the events of these activities, linking their predecessors and successors. |
| 500 | Frequenza delle attività | `frequence` | Tipo di entità, Operatore, Occorrenze | Keeps the events of the activities whose number of occurrences satisfies the condition. |
| 600 | Varianti | `variant` | Tipo di entità, Operatore, Occorrenze della variante | Removes the events of the entities whose variant occurs a number of times that satisfies the condition. |

Operators: `<`, `<=`, `=`, `!=`, `>`, `>=`. An analysis of an analysis is a child of it and starts
from its graph.

**Importa configurazione di analisi** creates an analysis from a JSON file in the format of the
exporter **Configurazione dell'analisi**; **Esempio di configurazione** produces a report with an
example built from the graph (its entity types, activities and time range). Example of a
configuration that excludes an activity of `order_process.csv`:

```json
{"excludeActivities": [{"activities": ["Create_Order"]}]}
```

## The aggregated graph

**Costruisci grafo aggregato** (group EKG) creates an `ekg_class` object: one `:Class` node per
distinct combination of the values the events have in the chosen **Tipi di entità**, linked to its
events with `:OBSERVED` and weighted by their number, and `:DF_C` relationships between classes
aggregated from the `:DF`. It has the visualizers **Grafo aggregato** (the class view first,
then the standard ones) and **Statistiche del grafo aggregato**, and **Interrogazioni** with the
group "Grafo aggregato". For `order_process.csv`, choose for example `Order`, `SupplierOrder`, `Item`
and `Invoice`.

## Exports

| Exporter | Kind | File |
|---|---|---|
| **JSON del grafo** | `ekg`, `ekg_class` | The parts chosen in **Contenuto**: `Event nodes`, `Entity nodes`, `CORR relationships`, `DF relationships`, `REL relationships` (and the class parts on an `ekg_class`). |
| **Configurazione dell'analisi** | `ekg` (an analysis) | The filters, re-importable. |
| **CSV** | `table` | The table. |
| **OCEL 2.0 JSON** | `ocel_tables` | The log, with the extension of the imported file. |
| **Report in JSON** | `report` | The blocks of the report. |
| **File originale** | `text` | The imported file. |

## Packages

`/packages` lists every package with its state (active, disabled, failed), version and
contributions. **Installa da zip** uploads a zip made with `npm run pack` (see
[[Writing a package]]); it works only when the server has `SOUP_ALLOW_PACKAGE_INSTALL=true` (the
default of `docker-compose.yaml`). A package can be disabled (with the packages that depend on it,
after a confirmation), enabled again, and removed if it was installed (shipped packages can only be
disabled). Its contributions appear or disappear at once, without a reload.
