# Installation

## With Docker Compose

Requirements: [Git](https://git-scm.com/downloads) and [Docker](https://www.docker.com/get-started/)
(Docker Desktop on Windows and macOS).

```sh
git clone https://github.com/AlessioPiana54/soup.git
cd soup
docker compose -p soup-tool up --build
```

Then open [http://localhost:4200](http://localhost:4200). `-p soup-tool` is the project name: the
volumes are called `soup-tool_soup-volume`, `soup-tool_soup-installed-packages` and so on. Stop the
stack with `docker compose -p soup-tool down` (the volumes stay; do not add `-v`, which removes the
datasets).

| Container | Image | Ports | What it does |
|---|---|---|---|
| `soup-app` | built from `soup-app/Dockerfile` (nginx) | 127.0.0.1:4200 → 80 | Serves the frontend. |
| `soup-engine` | built from `soup-server/Dockerfile` (Python 3.12.16) | 127.0.0.1:8080 | The backend: `/api/v3` and the package bundles, on waitress (one process, 8 threads). |
| `soup-database` | `memgraph/memgraph:3.13.2` | 127.0.0.1:7687 (Bolt), 127.0.0.1:7444 | Memgraph (no user, no password). |
| `soup-lab` | `memgraph/lab:3.13.2` | 127.0.0.1:3300 → 3000 | Memgraph Lab, the web interface of the database. |
| `volume-init` | `alpine:3.24.3` | | One-off, before the backend: fixes the owner of the files of the volumes, then exits. |

SOUP is for local use: every port is published on `127.0.0.1` only, so the stack is reachable
from this machine and from nobody else on the network. The browser reaches the backend directly at
`http://127.0.0.1:8080` (nginx has no proxy), and the backend accepts browser calls only from the app
(`SOUP_CORS_ORIGINS`) with the header `X-Soup-Client` on every change: see [[Security]].

### The volumes

- `soup-volume`, mounted on `/soup` in `soup-engine` and `soup-database`: one folder per dataset
  (`<name>/<name>.csv`, `<name>_entity.csv`, `<name>_config.json`, `Analyses/`, and for an OCEL log
  `<name>_ocel_qualifiers.csv` and `<name>_ocel_o2o.csv`), the catalog of the objects
  (`_catalog/objects/<id>.json`, `_catalog/thumbnails/<id>.svg`), the preferences
  (`_catalog/preferences.json`) and the files of the packages that keep their own data (`text/`,
  `csv_table/`, `ocel/`). The backend writes them; Memgraph reads the CSVs with `LOAD CSV`.
- `soup-installed-packages`, mounted on `/data/soup-packages` in `soup-engine`: the packages
  installed from zips and the enabled/disabled state of every package.
- `memgraph-data`, `memgraph-etc` and `memgraph-log`, mounted on `/var/lib/memgraph`, `/etc/memgraph`
  and `/var/log/memgraph` in `soup-database`: the Memgraph image declares these paths as `VOLUME`, and
  naming them leaves no anonymous volumes after a `down`. None of them needs a backup.

Persistence of Memgraph is off (`--storage-snapshot-interval-sec=0`,
`--storage-snapshot-on-exit=false`, `--storage-wal-enabled=false`,
`--data-recovery-on-startup=false`): the graph can always be rebuilt from the dataset files, so
Memgraph starts empty and the backend rebuilds the graph when an object is opened. `memgraph-data`
still takes about 390 MB, even with an empty database: it is space that the internal RocksDB stores of
Memgraph reserve, not the graph.

`soup-database`, `soup-lab`, `soup-engine` and `soup-app` have `restart: unless-stopped`: they come back after a
crash, and when Docker starts, unless they were stopped. If Memgraph restarts alone, the backend
rebuilds the graph when an object is opened ([[Troubleshooting]]).

`memgraph-etc` is filled from the image only when it is created. After changing the Memgraph tag,
remove it with the stack stopped (`docker volume rm soup-tool_memgraph-etc`), so the `memgraph.conf`
of the new image is used.

The backend runs as user `soup` with the UID and GID of the `memgraph` user of the Memgraph image,
so both can read and write the same files. Check them when changing the Memgraph tag:

```sh
docker run --rm --entrypoint id memgraph/memgraph:3.13.2 memgraph
# uid=101(memgraph) gid=103(memgraph) groups=103(memgraph)
```

They are `ARG SOUP_UID=101` and `ARG SOUP_GID=103` in `soup-server/Dockerfile`, and the same two
numbers are in the command of `volume-init` in `docker-compose.yaml`. `volume-init` runs at every `up`
and gives to `memgraph` only the files with another owner (for example the files that
older versions wrote as root); it removes and moves nothing. By hand:

```sh
docker compose -p soup-tool run --rm volume-init
```

### Backup and restore

One archive per volume, with a throwaway `alpine` container:

```sh
mkdir -p backup
docker run --rm -v soup-tool_soup-volume:/data -v "$PWD/backup":/backup alpine tar czf /backup/soup-volume.tgz -C /data .
docker run --rm -v soup-tool_soup-installed-packages:/data -v "$PWD/backup":/backup alpine tar czf /backup/soup-installed-packages.tgz -C /data .
tar tzf backup/soup-volume.tgz | head
```

Restore with the stack stopped (`docker compose -p soup-tool down`):

```sh
docker run --rm -v soup-tool_soup-volume:/data -v "$PWD/backup":/backup alpine sh -c "tar xzf /backup/soup-volume.tgz -C /data"
docker run --rm -v soup-tool_soup-installed-packages:/data -v "$PWD/backup":/backup alpine sh -c "tar xzf /backup/soup-installed-packages.tgz -C /data"
```

On Windows, in PowerShell use a full path (`-v C:\Users\me\soup\backup:/backup`); in Git Bash put
`MSYS_NO_PATHCONV=1` before each `docker run`.

### `vm.max_map_count`

Memgraph logs `vm.max_map_count 262144 is too low, increase to at least 524288` when the Linux
kernel that runs Docker has a low limit. On Docker Desktop for Windows:

```sh
wsl -d docker-desktop sysctl vm.max_map_count                # the current value
wsl -d docker-desktop sysctl -w vm.max_map_count=524288      # only if it is lower
```

It lasts until WSL restarts (also after a reboot). To keep it, add
`kernelCommandLine = sysctl.vm.max_map_count=524288` under `[wsl2]` in `%UserProfile%\.wslconfig`
and run `wsl --shutdown`. On Linux: `sudo sysctl -w vm.max_map_count=524288`, permanent in
`/etc/sysctl.conf`.

### Check that it runs

```sh
curl http://localhost:8080/api/v3/health
echo "SHOW VERSION;" | docker exec -i soup-database mgconsole
```

The first answers `{"http_status_code": 200, ..., "response_data": {"status": "ok", ...}}` with the
state of every tool (`status` is `degraded` and `problems` lists them when a tool is not healthy);
the second prints the version of Memgraph.

## Local development

Node **24.22.0** or later with npm 11 (`.nvmrc` at the root): `soup-app/package-lock.json` installs
with `npm ci` only with npm 11. Python **3.12** (3.10 is supported).

The backend runs in the environment of the project, `soup-server/.venv` (ignored by git), with the
exact versions of `requirements.txt`. The Python of the system only creates it: nothing is installed
into it.

```sh
# backend: soup-server/.venv with the libraries of the image plus pytest, ruff, vulture, mypy
cd soup-app
npm run setup:server              # python ../soup-server/scripts/setup_venv.py

# packages: @soup/sdk and the bundle (app/dist/index.js) of every package with an app/ part
cd ../soup-packages
npm ci
npm run build:packages

# host frontend
cd ../soup-app
npm ci
```

`npm run setup:server` runs `soup-server/scripts/setup_venv.py` (standard library only, any Python
3.10 or later): it creates `.venv` (or reuses it), upgrades pip, installs `requirements-dev.txt` and
prints the Python of the environment and the versions of Flask, Werkzeug, pandas and numpy. Run it
again after a change of `requirements*.txt`. The same by hand:

```sh
# Windows (PowerShell)
cd soup-server
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install --upgrade pip
.venv\Scripts\python.exe -m pip install -r requirements-dev.txt

# Linux and macOS
cd soup-server
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements-dev.txt
```

Use that Python for the backend commands (`.venv\Scripts\python.exe` on Windows, `.venv/bin/python`
on Linux and macOS) or activate the environment first (PowerShell `.venv\Scripts\Activate.ps1`, Git
Bash `source .venv/Scripts/activate`, Linux and macOS `source .venv/bin/activate`). `app.py` and the
e2e backend check at startup that Flask, Werkzeug, pandas and numpy have the versions of
`requirements.txt`, and stop with a message otherwise (see [[Troubleshooting]]).

### Frontend against the Docker backend

```sh
docker compose -p soup-tool stop angular
cd soup-app
npm start                          # ng serve, http://localhost:4200
```

The development build calls `http://127.0.0.1:8080/api/v3` (`src/environments/environment.ts`), the
backend of the stack.

### Backend from the sources

```sh
docker compose -p soup-tool stop flask
cd soup-server
MEMGRAPH_HOST=localhost SOUP_STORAGE_KIND=docker .venv/bin/python app.py   # Windows: .venv\Scripts\python.exe app.py
```

`app.py` runs the Flask development server on port 8080 with the same engine as the image
(`wsgi.py`, waitress). Outside Docker the backend cannot mount `/soup`, so `SOUP_STORAGE_KIND=docker`
makes it write the datasets into the `soup-database` container through the Docker API of your
machine (the files belong to root until the next `docker compose up`, when `volume-init` gives them
back to `memgraph`). Installed packages go to `soup-server/instance/packages`. `SOUP_DEBUG=1` turns
on Flask's debug mode: never on a port others can reach.

The environment variables are listed in [Package reference](Package-reference#environment-variables).
