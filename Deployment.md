# Deployment

Running the server. For pointing a client at one, see [Installing](Installing).

The server drives a Selenium Grid and does nothing without one, so each way of running it below is a
question of where it runs and how it reaches the Grid. `grid.url` defaults to
`http://localhost:4444`. Every setting can come from a YAML config file, the environment or a flag;
[Configuration](Configuration) lists them in all three spellings.

## stdio

One process, one client, no network. The client launches the server and talks to it over pipes.
It is the simplest option and the least shareable: with the default in-memory store, the workspace
lasts as long as the process.

```bash
TRANSPORT=stdio GRID_URL=http://grid:4444 selenium-flow
```

A bare `selenium-flow` serves stdio too: with no `TRANSPORT`, stdio is the default. The image sets
`TRANSPORT=http`, so a container serves HTTP.

There is no token, because whoever can start the process is already inside the trust boundary. The
one client's workspace is named `stdio`. The admin UI, signed file links and MCP Apps all need HTTP,
so none of them exist in this mode.

## HTTP

The usual way to run it. One process serves any number of clients over Streamable HTTP at `/mcp`
and JSON at `/browser/*`, both under `ROUTE_PREFIX` when it is set.

```bash
TRANSPORT=http AUTH_TOKEN=… GRID_URL=http://grid:4444 PORT=8000 selenium-flow
```

Run one replica. MCP transport sessions live in the process's memory, and so does what the server
learned about each client, such as whether it reads resources. A restart does not touch the
browser, which lives on the Grid, and the workspace name leads back to it.

For workspaces to survive a restart, set `STORE_ENGINE=redis` and point `REDIS_HOST` at a Redis,
with `REDIS_PORT`, `REDIS_DB`, `REDIS_USERNAME`, `REDIS_PASSWORD` and `REDIS_SSL` as it needs. The
store holds each workspace's record, with the Grid id of its open session. Keys start
`selenium-flow:workspace:` unless `STORE_PREFIX` names another first part. A Redis that cannot be
reached stops the server as it starts.

## Docker

`docker compose up --build` in a checkout starts the server on `localhost:8000`, with the admin UI at
its root, and a standalone Grid on `localhost:4444`, with auth off.

For your own compose file, the published image is
[`kubed/selenium-flow`](https://hub.docker.com/r/kubed/selenium-flow):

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

Without `SE_NODE_ENABLE_MANAGED_DOWNLOADS` the browser saves downloads into a directory nothing can
reach, and `session://downloads` never lists them. Screenshots and prints need `DATA_DIR` instead.
Chrome crashes under Docker's default 64 MB of shared memory, hence `shm_size`.

## Recordings

`open_session(record=true)` needs `DATA_DIR`, `RECORDING_ENABLED=true`, and the node's `/videos`
delivered into `RECORDING_DIR` (default `$DATA_DIR/recordings`). Keep `SE_NODE_MAX_SESSIONS=1` on
recording nodes. The Grid has no endpoint to download a recording, so delivery is yours to choose:

- A shared volume: mount the same directory at the nodes' `/videos` and at `RECORDING_DIR`.
- rclone, to anything: set `SE_UPLOAD_DESTINATION_PREFIX` and an `RCLONE_CONFIG_<REMOTE>_*` remote
  on the nodes. Leave `--inplace` out of `SE_UPLOAD_OPTS`, so rclone writes `*.partial` and renames,
  which this server waits for.
- A local folder, for stdio or compose: bind-mount it into the Grid container at `/videos`.

A recording is matched to its session by the Grid's session id anywhere in its path below
`RECORDING_DIR`. Keep `SE_VIDEO_FILE_NAME=auto`, since a fixed name gives every session one file, and
keep `SE_VIDEO_FILE_NAME_SUFFIX=true` or `SE_VIDEO_SESSION_SUBFOLDER=true` so the id is in the path.
The full rules are in the [spec](https://github.com/kubed-io/selenium-flow/wiki/workspace-files).

In `docker-compose.yaml`, saved flows, kept files and recordings are commented out. Run
`mkdir -p data/recordings && chmod -R 777 data` once (Docker creates a missing bind-mount folder as
root, and the image runs as user 65534), then uncomment the lines its comments name.
