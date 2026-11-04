# SOUP wiki

**SOUP** is a web application for **object-centric process mining**. It reads event logs (CSV) and
OCEL 2.0 logs, builds an **Event Knowledge Graph (EKG)** on Memgraph and lets you explore, filter,
aggregate and export it. Every feature comes from a **package**, and packages can be installed while
the application runs.

## Pages

| Page | What it covers |
|---|---|
| [[Installation]] | Docker Compose, the volumes and their backup, local development. |
| [[User guide]] | Importing a CSV or an OCEL log, the workspace, the visualizers, analyses and filters, the aggregated graph, exports, packages. |
| [[Architecture]] | The core as a mediator, typed objects, contributions, tools, extension points and events. |
| [[Writing a package]] | A complete package step by step: importer, operation, visualizer, exporter, analysis filter. |
| [[API v3]] | Every route of `/api/v3`, with examples. |
| [[Security]] | Local use only: ports on 127.0.0.1, protection from the requests of other sites, trusted packages. |
| [[Package reference]] | Each shipped package: contributions, kinds, extension points, events, variables. |
| [[Testing and CI]] | The test suites, the lint, the smoke tests on Memgraph and the GitHub Actions workflow. |
| [[Troubleshooting]] | Ports, `vm.max_map_count`, volume permissions, legacy datasets, Python environments, known limitations. |
| [[Changelog]] | What changed in the 2026 rework, by area. |

## Examples used in these pages

- [`soup-app/public/help/order_process.csv`](https://github.com/AlessioPiana54/soup/blob/master/soup-app/public/help/order_process.csv):
  an event log with 21 events and the columns `EventID`, `Activity`, `Timestamp`, `Actor`, `Order`,
  `SupplierOrder`, `Order_Details`, `Item`, `Invoice`, `Payment`, `Tray`.
- [`soup-packages/ocel/tests/fixtures/orders.json`](https://github.com/AlessioPiana54/soup/blob/master/soup-packages/ocel/tests/fixtures/orders.json):
  an OCEL 2.0 log with 5 events (`place order`, `pick item`, `pay order`), 6 objects of the types
  `order`, `item` and `customer`, qualified event-object relationships and object-object
  relationships (`contains`, `ordered by`).

More event logs are in [soup-validation](https://github.com/soup-ocpm/soup-validation).

SOUP is released under the MIT License. Original author: Alessio Giacché; contributors: Sara
Pettinari; research activities with Lorenzo Rossi; plugin architecture, package system and v3 API by
Alessio Pianaroli (2026). The details are in [[Changelog]].

> 💭 Our tool is called _Soup_, with a logo showcasing a mix of rainbow noodles, symbolizing the
> dynamic and interconnected flow of object-centric process mining, much like the iconic image of
> rainbow spaghetti.
