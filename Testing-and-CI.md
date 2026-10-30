# Testing and CI

All the commands run from the repository root, with the virtual environment of [[Installation]]
active and `npm ci` done in `soup-packages` and `soup-app`.

## Backend

```sh
cd soup-server
python -m pytest                     # soup-server/tests and soup-packages/*/tests
python -m pytest --cov               # with the coverage of soup/ and soup-packages/
python scripts/lint.py               # ruff, vulture, mypy --strict: exit code 1 on any message
python scripts/lint.py --counts      # the number of messages per tool and area
python scripts/metrics.py            # lines, files, ruff warnings, cyclomatic complexity
```

The Python tests use `tests.fakes`: `FakeDatabase` instead of Memgraph and the `local` storage in a
temporary folder, so they need neither Docker nor Memgraph. They run on Python 3.10 and 3.12
(`pyproject.toml` checks the code for 3.10). Some of them check the architecture rather than the
behaviour:

| Test | Checks |
|---|---|
| `test_architecture_boundaries.py` | The core imports none of pandas, neo4j, docker, Flask; only `soup/api` imports Flask; packages import other packages only through the `api.py` of their `requires`; tools and libraries are declared; `soup-app` imports only the SDK; no package imports host code; no frontend calls an older API. |
| `test_contributions_contract.py` | Every contribution of the shipped packages honours its base class. |
| `test_cypher_compatibility.py` | No query uses what the Memgraph of `docker-compose.yaml` lacks; the images of compose and of the smoke tests match. |
| `test_legacy_routes.py` | The served routes equal `tests/fixtures/api_v3_routes.json` (regenerate with `python -m tests.tools.dump_v3_routes`). |
| `test_requirements.py` | numpy, pandas, neo4j and docker are pinned and satisfy the `python_dependencies` of every package. |
| `test_build_step_orders.py` | The build steps of the shipped packages have distinct orders. |
| `test_compose_storage.py` | The backend of compose has no Docker socket, uses the `local` storage on the shared volume and runs as the UID/GID of Memgraph. |
| `test_ci_workflow.py` | The workflow uses the Python, Node and Memgraph versions of the Dockerfiles and of compose. |

## Packages

```sh
cd soup-packages
npm run lint                         # eslint (complexity and function length limits), knip, tsc of the SDK
npm test                             # Vitest in jsdom: */app/test and sdk/test
npm run build:packages               # the SDK, then type check and esbuild of every app/ -> app/dist/index.js
npm run pack -- ocel                 # dist/ocel-1.0.0.zip
```

In the unit tests `@soup/sdk` is resolved to its sources (`vitest.config.mjs`), so they do not need
a build first.

## Host frontend

```sh
cd soup-app
npm run lint                         # ng lint, knip, tsc of the app, of the specs and of e2e/
npm run test:v3                      # unit tests once: @angular/build:unit-test with Vitest and jsdom
npm test                             # the same, in watch mode
npm run build                        # production build
npm run e2e                          # Playwright, with the installed Chrome
```

The end-to-end tests start their own servers on their own ports, never the ones of the Docker
stack: the backend `python -m tests.e2e_server` (in-memory catalog and preferences, no Memgraph;
the specs install the packages they need from zips) on 8081, and `ng serve --configuration e2e` on
4201. The backend is started with the `python` found on the `PATH`: it must be the one of the
virtual environment (see [[Troubleshooting]]).

## Smoke tests on Memgraph

They run every query of `ekg_views` (with the build step of the OCEL relationships) and of
`ekg_analysis` against a real Memgraph, on a small sample graph. Each empties the database first.

```sh
docker run -d --rm --name ekg-views-smoke -p 17687:7687 memgraph/memgraph-mage:3.13.2
cd soup-server
python ../soup-packages/ekg_views/tests/memgraph_smoke.py        # default bolt://localhost:17687
docker stop ekg-views-smoke

docker run -d --rm --name ekg-analysis-smoke -p 17688:7687 memgraph/memgraph-mage:3.13.2
python ../soup-packages/ekg_analysis/tests/memgraph_smoke.py     # default bolt://localhost:17688
docker stop ekg-analysis-smoke
```

Never point them at a Memgraph with data you want to keep.

## Continuous integration

`.github/workflows/ci.yml` runs on every push and pull request, one job per area, with caches of
pip, npm and the Docker layers:

| Job | Steps |
|---|---|
| `backend` | `pip install -r requirements-dev.txt`, `python -m pytest` on Python 3.10 and 3.12.16; `python scripts/lint.py` on 3.12.16. |
| `packages` | `npm ci`, `npm run lint`, `npm test`, `npm run build:packages`, `npm run pack -- ocel`. |
| `app` | `npm ci` in `soup-packages` and `soup-app`, `npm run lint`, `npm run test:v3`, `npm run build`, Chrome for Playwright, `npm run e2e`; the Playwright results are kept when it fails. |
| `memgraph` | A `memgraph/memgraph-mage:3.13.2` service and the two smoke tests. |
| `docker` | The build of the two images, without pushing them. |

Python and Node are the versions of the Dockerfiles (3.12.16, 24.22.0); `test_ci_workflow.py` fails
when one of them, or the Memgraph tag, changes and the workflow does not.
