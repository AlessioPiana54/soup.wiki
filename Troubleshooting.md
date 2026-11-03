# Troubleshooting

## A port cannot be bound on Windows

Windows (Hyper-V, WinNAT) reserves ranges of TCP ports, often including 2981-3080: Memgraph Lab is
therefore published on 3300 (`"3300:3000"` in `docker-compose.yaml`), not 3000. To see the reserved
ranges:

```sh
netsh interface ipv4 show excludedportrange protocol=tcp
```

If another port of the stack (4200, 8080, 7687, 7444, 3300) is reserved or busy, change the host
side of its mapping in `docker-compose.yaml`. The frontend calls the backend at
`http://127.0.0.1:8080`, so the backend must stay on 8080.

## Memgraph warns about `vm.max_map_count`

```
Max virtual memory areas vm.max_map_count 262144 is too low, increase to at least 524288
```

The setting belongs to the Linux kernel that runs Docker, and on Docker Desktop it goes back to the
default when WSL restarts (for example after a reboot):

```sh
wsl -d docker-desktop sysctl vm.max_map_count             # read it
wsl -d docker-desktop sysctl -w vm.max_map_count=524288   # if it is lower: raise it until WSL restarts
```

To keep it, add `kernelCommandLine = sysctl.vm.max_map_count=524288` under `[wsl2]` in
`%UserProfile%\.wslconfig` and run `wsl --shutdown`. On Linux: `sudo sysctl -w
vm.max_map_count=524288`, permanent in `/etc/sysctl.conf`.

## Permission denied on the volume

The backend runs as an unprivileged user with the UID and GID of the `memgraph` user (101 and 103
in `memgraph/memgraph-mage:3.13.2`). Files written by root (an older version of SOUP, the `docker`
storage of a local backend, a manual copy) cannot be changed by it until `volume-init` gives them
back, which happens at every `docker compose up`. By hand:

```sh
docker compose -p soup-tool run --rm volume-init
docker exec soup-database sh -c 'find /soup ! -user memgraph | wc -l'   # 0 when every file is right
```

After changing the Memgraph tag, check that the UID and GID are still 101 and 103 (see
[[Installation]]).

## "The graph of dataset ... cannot be built"

```
The graph of dataset 'try' cannot be built: event_id, timestamp and activity must be three different columns: 'Timestamp' is used for event_id, timestamp, activity
```

A dataset created by an older version of SOUP may use one column for two of the three standard
roles. Its object stays in the workspace and **Statistiche** shows its metadata and the reason, but
its graph cannot be built: import the original file again with a correct mapping.

## An OCEL EKG has no `:REL` or qualifiers

EKGs imported from OCEL before the relationships entered the graph do not have the two files their
build step reads; **Statistiche** says so. Import the file again with **OCEL 2.0 come EKG su
Memgraph**, or run **Scomponi in EKG** again on its tables.

## "Requirements check failed" (or a 500 with `_max_content_length`)

```
Requirements check failed: this Python does not have the libraries of requirements.txt.
  Python in use: C:\Users\me\AppData\Local\Programs\Python\Python312\python.exe
  Flask: found 2.3.3, required ==3.1.3
  pandas: found 3.0.6, required ==2.2.3
```

`app.py` or the e2e backend (`python -m tests.e2e_server`) was started with a Python whose
libraries are not the ones of `requirements.txt`, usually the Python of the system. Before this
check the server started anyway and failed later: `npm run e2e` reported `Error: install soup_base`,
`Expected: 201, Received: 500`, and the backend `'SoupRequest' object has no attribute
'_max_content_length'`. Prepare the environment of the project and use its Python:

```sh
cd soup-app
npm run setup:server          # creates or updates soup-server/.venv, prints the versions
npm run e2e                   # finds soup-server/.venv by itself
```

Run `app.py` with `soup-server/.venv/Scripts/python.exe` (Windows) or `soup-server/.venv/bin/python`
(Linux and macOS), or activate the environment first. `SOUP_PYTHON` chooses the Python of the e2e
backend; `SOUP_SKIP_REQUIREMENTS_CHECK=1` starts without the check (at your own risk).

## The health is "degraded"

`GET /api/v3/health` lists the tools that are not healthy in `problems`. Typical causes: Memgraph is
still starting (the first answers may fail for some seconds), Memgraph is not reachable at
`MEMGRAPH_HOST`/`MEMGRAPH_PORT`, or the storage cannot be reached (with `SOUP_STORAGE_KIND=docker`,
Docker Desktop must be running and the container `SOUP_CONTAINER_NAME` must exist).

## The page opens but shows no data from another machine

SOUP is for local use: `docker-compose.yaml` publishes its ports on `127.0.0.1` only, and the
frontend calls the backend at `http://127.0.0.1:8080` (`src/environments/environment.ts`; nginx has
no proxy). It works only on the machine that runs the stack, on purpose: see [[Security]].

## "Missing header X-Soup-Client" or "Origin ... not allowed" (403)

The backend refuses a request that changes data without the header `X-Soup-Client: 1`, or coming
from a page that is not the app ([[Security]]). From a script or curl, add `-H "X-Soup-Client: 1"`.
If you serve the app from another address (another port of `ng serve`, a different host name), add
its origin to `SOUP_CORS_ORIGINS`: otherwise the browser also blocks its calls (CORS errors in the
console).
