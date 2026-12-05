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

## Kubernetes

Run the server beside the Grid, in a Deployment with one replica, and give it these:

- The config file as a ConfigMap. Render `config.yaml` with a `configMapGenerator`, mount it at
  `/etc/selenium-flow/config.yaml`, and set `CONFIG_FILE` to that path.
- A generated token. An External Secrets `Password` generator mints it and an `ExternalSecret`
  turns it into a Secret the Deployment reads with `envFrom`, so no value exists in git or in a
  vault first. [Administration](Administration#rotating-it) has the rotation.
- Labels declared on the generated Secret, if you deploy with `kubectl apply --applyset`. A Secret
  that inherits the `ExternalSecret`'s labels looks like a member of the applyset, and the next
  apply prunes it, rotating the token out from under every client.
- An emptyDir at `/tmp` when the root filesystem is read-only. Uploads stage there, and without it
  they fail with *"No usable temporary directory"*.
- `enableServiceLinks: false` on the pod, so a Service named `redis` cannot inject a `REDIS_PORT`
  that stops the boot ([Configuration](Configuration#the-environment-is-lenient-the-file-is-not)).
- `terminationGracePeriodSeconds` above `GRACEFUL_TIMEOUT` (15 s by default) plus any preStop
  sleep, so a rollout lets the calls in flight finish ([Configuration](Configuration#server)).

### One host, two halves

Put the Grid console and this server on one origin, the Grid at `/` and the server under `/flow`.
The admin UI frames the Grid console as a tab, and on one origin the console's live view needs no
cross-origin exception. With Traefik and a `stripPrefix` middleware:

```yaml
annotations:
  traefik.ingress.kubernetes.io/router.middlewares: flow-selenium-flow-strip@kubernetescrd
spec:
  rules:
  - host: selenium.example.com
    http:
      paths:
      - path: /flow
        pathType: Prefix
        backend: { service: { name: selenium-flow, port: { name: http } } }
      - path: /
        pathType: Prefix
        backend: { service: { name: selenium-grid-selenium-hub, port: { number: 4444 } } }
```

Traefik matches the longest path first, so `/flow` wins over the Grid's catch-all. There are two
ways to handle the prefix:

- Strip it at the ingress, as above. The server runs at its root and knows nothing of the mount, so
  `PUBLIC_BASE_URL` must say where it really lives: `https://selenium.example.com/flow`.
- Set `ROUTE_PREFIX=/flow` and drop the `stripPrefix`. The served paths and the public URL then
  agree, and a link the server hands out works without a second setting to keep in step.

The admin UI works either way, since it derives everything from its own path. `/health`,
`/started` and `/ready` answer at the root only, whatever the prefix, so a probe does not depend on
the choice. `/info` answers at the root and under the prefix.

### Behind agentgateway

An agentgateway in front of `/mcp` can register this server two ways. Set `mcp.provider` in
neither: for Keycloak it makes the gateway rewrite the issuer, and RFC 9207 clients then reject it
(agentgateway#3668).

The gateway names the workspace for a caller and sends it as `Sf-Workspace`. A Claude.ai connector
sends one static header for the whole organisation, so without a name in the URL every member shares
one browser ([Workspaces](Workspaces#name-it)).

The gateway holds the token. It validates the caller's Keycloak JWT and sends the server's own token
to the backend as `Authorization: Bearer <value>`. The server sees the admin and needs no `oidc`
settings:

```yaml
kind: AgentgatewayPolicy
spec:
  backend:
    auth:
      secretRef:
        name: selenium-flow-token
        key: AUTH_TOKEN
```

Or the server verifies. With `oidc.issuer`, `oidc.audience`, `oidc.jwks_uri` and `oidc.roles` set
(see [Configuration](Configuration)), the gateway passes the caller's JWT on, and the server checks
it and sees who is calling:

```yaml
kind: AgentgatewayPolicy
spec:
  backend:
    auth:
      passthrough: {}
```

Either way the REST routes and signed links stay token-only, and the gateway routes `/mcp` alone.

### The admin UI's sign-in

For people to sign in to the admin UI with the issuer, add a client for it in the realm:
`selenium-flow-admin`, *Client authentication* off (public), *Standard flow* only, PKCE `S256`,
*Valid redirect URIs* the UI's own URL (`https://selenium.example.com/flow/`), *Web origins* `+`, and
the client scope that puts the MCP audience and the `roles` claim in a token as a default scope.
Then set `oidc.client_id: selenium-flow-admin` and `oidc.admin_roles: [admin]`. The page shows
*Sign in with OIDC* under the token field, and a person without an admin role is told so. Do not set
`oidc.audience` to the client id: the admin door would then accept an ID token.
