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

## The end-to-end tests fail with a 500 when installing a package

```
Error: install soup_base
Expected: 201
Received: 500
```

`npm run e2e` starts its backend with the `python` found on the `PATH`. If that is a system Python
with other versions of the libraries (for example another Flask or pandas 3), the backend fails.
Activate the virtual environment before running the tests:

```sh
source soup-server/.venv/Scripts/activate      # Git Bash on Windows; Linux and macOS: source soup-server/.venv/bin/activate
python -c "from importlib.metadata import version; print(version('flask'), version('pandas'))"   # 3.1.3 2.2.3
cd soup-app && npm run e2e
```

## The health is "degraded"

`GET /api/v3/health` lists the tools that are not healthy in `problems`. Typical causes: Memgraph is
still starting (the first answers may fail for some seconds), Memgraph is not reachable at
`MEMGRAPH_HOST`/`MEMGRAPH_PORT`, or the storage cannot be reached (with `SOUP_STORAGE_KIND=docker`,
Docker Desktop must be running and the container `SOUP_CONTAINER_NAME` must exist).

## The page opens but shows no data from another machine

The frontend calls the backend at `http://127.0.0.1:8080` (the production build uses
`src/environments/environment.ts`), so it works only on the machine that runs the stack. The `/api/`
proxy in `soup-app/nginx.conf` does not reach the backend container.
