# Deployment

On this page you run the server yourself: over stdio, over HTTP, in Docker, with recordings. Each
one is a choice of where the server runs and how it reaches its [Selenium Grid][], because the
server drives a Grid and does nothing without one. `grid.url` defaults to `http://localhost:4444`.

Every setting can come from a YAML config file, the environment or a flag;
[Configuration](Configuration) lists them in all three spellings. To point a client at a running
server, see [Installing](Installing). For a cluster, see [Kubernetes](Kubernetes).

## stdio

One process, one client, no network. The client launches the server and talks to it over pipes. It
is the simplest way and the least shareable: with the default in-memory store, the workspace lasts
as long as the process.

```bash
TRANSPORT=stdio GRID_URL=http://grid:4444 selenium-flow
```

Change `grid` to your Grid's host. A bare `selenium-flow` serves stdio too, since stdio is the
default when `TRANSPORT` is unset. The Docker image sets `TRANSPORT=http`, so a container serves
HTTP.

There is no token, because whoever can start the process is already inside the trust boundary. The
one client's workspace is named `stdio`. The admin page ([Administration](Administration)), signed
file links and [MCP Apps][] all need HTTP, so none of them exist in this mode.

## HTTP

This is the usual way to run it. One process serves any number of clients over Streamable HTTP at
`/mcp` and JSON at `/browser/*`, both under `ROUTE_PREFIX` when it is set. [HTTP API](HTTP-API)
covers the JSON side.

```bash
AUTH_TOKEN=$(openssl rand -hex 32) TRANSPORT=http GRID_URL=http://grid:4444 PORT=8000 selenium-flow
```

`AUTH_TOKEN` is the secret every client sends, and the command makes a fresh one each time it runs.
To keep one, run `openssl rand -hex 32` once and store the result; [Authentication](Authentication)
covers using and rotating it. `grid` is your Grid's host, as above.

Run one replica. MCP transport sessions live in the process's memory, and so does what the server
learned about each client, such as whether it reads resources. A restart does not touch the browser,
which lives on the Grid, and the workspace name leads back to it.

### Keeping workspaces across restarts

For workspaces to survive a restart, set `STORE_ENGINE=redis` and point `REDIS_HOST` at a [Redis][].
Add `REDIS_PORT`, `REDIS_DB`, `REDIS_USERNAME`, `REDIS_PASSWORD` and `REDIS_SSL` as it needs. The
store holds each workspace's record, with the Grid id of its open session. Keys start
`selenium-flow:workspace:` unless `STORE_PREFIX` names another first part. A Redis that cannot be
reached stops the server as it starts.

## Docker

`docker compose up --build` in a checkout of the repo starts the server on `localhost:8000`, with
the admin page at its root, and a standalone Grid on `localhost:4444`, with auth off. That is the
setup [Getting started](Getting-Started) walks through.

For your own compose file, use the published image, [`kubed/selenium-flow`][image]:

```yaml
services:
  selenium-flow:
    image: kubed/selenium-flow:latest
    environment:
      GRID_URL: http://selenium:4444
      AUTH_TOKEN: ${AUTH_TOKEN}
      SESSION_PAGE_LOAD_TIMEOUT: "30"
    ports:
      - "8000:8000"
    depends_on:
      - selenium

  selenium:
    image: selenium/standalone-chrome:latest
    shm_size: 2gb
    environment:
      SE_NODE_ENABLE_MANAGED_DOWNLOADS: "true"
      SE_VNC_NO_PASSWORD: "true"
```

Compose reads `${AUTH_TOKEN}` from your shell. Run `export AUTH_TOKEN=$(openssl rand -hex 32)`
first, or the server starts with auth off.

Three settings in the file matter:

- `SE_NODE_ENABLE_MANAGED_DOWNLOADS`: without it the browser saves downloads into a directory
  nothing can reach, and `session://downloads` never lists them. Screenshots and prints need
  `DATA_DIR` instead.
- `shm_size`: Chrome crashes under Docker's default 64 MB of shared memory.
- `depends_on`: the server starts after the Grid container, though not after the Grid is ready. An
  unreachable Grid does not stop the boot; browser calls fail until it answers.

## Recordings

`open_session(record=true)` films the session. It needs `DATA_DIR`, `RECORDING_ENABLED=true`, and
the node's `/videos` delivered into `RECORDING_DIR` (default `$DATA_DIR/recordings`). Keep
`SE_NODE_MAX_SESSIONS=1` on recording nodes. The Grid has no endpoint to download a recording, so
delivery is yours to choose:

- A shared volume: mount the same directory at the nodes' `/videos` and at `RECORDING_DIR`.
- rclone, to anything: set `SE_UPLOAD_DESTINATION_PREFIX` and an `RCLONE_CONFIG_<REMOTE>_*` remote
  on the nodes. Leave `--inplace` out of `SE_UPLOAD_OPTS`, so rclone writes `*.partial` and renames,
  which this server waits for.
- A local folder, for stdio or compose: bind-mount it into the Grid container at `/videos`.

The server matches a recording to its session by the Grid's session id anywhere in its path below
`RECORDING_DIR`. Keep `SE_VIDEO_FILE_NAME=auto`, since a fixed name gives every session one file, and
keep `SE_VIDEO_FILE_NAME_SUFFIX=true` or `SE_VIDEO_SESSION_SUBFOLDER=true` so the id is in the path.
The [workspace files spec][workspace-files] has the full rules.

In the repo's `docker-compose.yaml`, saved flows, kept files and recordings are commented out. To
turn them on, run `mkdir -p data/recordings && chmod -R 777 data` once (Docker creates a missing
bind-mount folder as root, and the image runs as user 65534), then uncomment the lines its comments
name. To play, keep or share a recording, see [Files](Files).

---

See also: [Kubernetes](Kubernetes) to run it in a cluster · [Authentication](Authentication) for the
token · [Configuration](Configuration) for every setting · [Files](Files) for what you do with a
recording

[image]: https://hub.docker.com/r/kubed/selenium-flow
[MCP Apps]: https://modelcontextprotocol.io/extensions/apps/overview
[Redis]: https://redis.io/
[Selenium Grid]: https://www.selenium.dev/documentation/grid/
[workspace-files]: https://github.com/kubed-io/selenium-flow/wiki/workspace-files
