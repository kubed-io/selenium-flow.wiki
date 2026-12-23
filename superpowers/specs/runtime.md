# Runtime

What the process does from start to stop and what it keeps while it runs. This area holds the
cross-cutting facts no single area owns: what is built in what order and what stops the boot, what
the probes track, how the server shuts down, what survives a restart, which code runs on which
thread, where every byte of data lives, what ships in the wheel and the image, every cap in one
table, and where Chrome and Firefox differ.

## Use cases

- An operator restarts the pod and knows which workspaces, files, captures and live views survive.
- An engineer adds an `async` tool and knows what it must not call, or a sync tool and knows what
  it costs.
- A packager builds the wheel without the admin UI and the server still starts.
- An engineer raising a limit finds its value, config key and owning requirement in one place.

## Neighbours

**RUN-1.** Each area owns the behaviour behind its row: [config.md](config.md) the settings and
what a bad one does at start, [workspaces-and-sessions.md](workspaces-and-sessions.md) the store,
the monitor and the turn, [workspace-files.md](workspace-files.md) the folders and recordings,
[grid.md](grid.md) the Grid contract, [protocol.md](protocol.md) FastMCP,
[errors-and-logging.md](errors-and-logging.md) log levels and failure wording.

## Starting

**RUN-2.** `selenium-flow` is `kubed.selenium_flow.main:cli`, a function that composes a
`kubed.mcp.Cli` ([quick-mcp CLI-2][cli]) for each call and returns its exit code. Its commands are `serve`, the default, `schema` and `check`, beside `-h` and `--help`
(CFG-13) and `--version`, which prints `selenium-flow` and the distribution's version. The order
is the `Cli`'s (CLI-8): it loads the config (CFG-8), and for a command at the `build` stage it then
sets logging up from the loaded `logging` section (ERR-24), calls `main.build` and runs the
command.
- `serve` (`main._serve`) runs at the `build` stage. `main.build` builds the server with
  `create_app(loaded=…, components=…)`, handed the components of its call, logs one `config=` line and its warnings
  (CFG-35, CFG-36), and returns the server's `SeleniumQuickMCP`. The line's `secrets=` part
  (`main._secrets_summary`) is `<n> dir` or `<n> dirs` and `<n> from config`, then `, mapped per
  workspace` when the `workspace` kind built something, then `, temp in <engine>` when the `temp`
  kind built, with `, encrypted` when `secrets.temp.key` is set: `secrets=0 dirs, 0 from config,
  temp in redis, encrypted`. It never counts or names a temp secret, and reads `off` only for a
  catalogue no kind built anything into, which a server's never is (SEC-8). `_serve` runs the `SeleniumMCP`
  that `SeleniumQuickMCP` carries as `selenium`: its `run()` mounts `{prefix}/mcp` with its
  middleware, and `QuickMCP.run` reads the top-level `transport`, and `server.host` and
  `server.port` (CFG-37, PROT-8).
- `schema` prints the config's JSON Schema, and builds and loads nothing.
- `check` (`main._check`) runs at the `load` stage: it runs `config.refusal` (CFG-29) on the loaded
  config and the environment the `Cli` was given, then prints kubed-mcp's boot line for the loaded
  config, with the userinfo cut out as the logged line's is (ERR-36). It builds nothing, so the CFG-33 checks, which need the disk and move the data folder,
  are `serve`'s only.

Each call of `main.cli` builds its own components, a `WorkspaceStoreComponent` and a `GridComponent`.
It hands both to its `Cli`, which hands them to the load and to `main.build`. The server
`main.build` builds binds them to itself (`bind`), and an unbound one raises `RuntimeError` when it
is started or probed. Nothing at module level
in this package keeps a call's components or its server, and two calls in one process share no
component and no server.

**RUN-3.** The build runs in this order, each part existing for the ones after it:

1. the MCP app, a `SeleniumQuickMCP` with its lifespan, which carries the server as `selenium`:
   under the `Cli`, `SeleniumQuickMCP(SERVER_NAME, loaded=…, ...)` from the config the `Cli`
   loaded (CFG-8), then the components bound to the server; built in code,
   `SeleniumQuickMCP(SERVER_NAME, sections=SECTIONS, components=[...], ...)`, which loads the config (CFG-15); then the wire-logger holds and
   the boot-line filter (ERR-28, ERR-36), the `redis.host` warning (CFG-62) and `config.refusal`
   (CFG-29);
2. the Grid client (no request is sent);
3. the workspace store, a Redis one with no client yet (WS-8), then the pointer and tab stores on
   the same backend, and the `Actions`;
4. the flow and file store over `data.dir`, then the temp secrets' store (SEC-79), whose key is
   read here (CFG-63);
5. the event bus, capture, the live view's page follower and the session monitor;
6. control and the tunnels, the BiDi channels and the recording collector;
7. the secrets catalogue and the workspaces object;
8. the auth doors, whose MCP door is set as `mcp.auth`, then the `Actions` and the `Controls` as
   the app's singletons;
9. the tools, the plugin (`add_plugin`: the skills, the prompts and the agents; PLG-13), resources,
   `show`, files tools, flow tools and secret routes;
10. the middleware;
11. the HTTP routes and the admin routes.

**RUN-4.** The lifespan starts kubed-mcp's built-ins first, among them the store's ping of Redis
when `store.engine` is `redis` (CFG-34), then this server's three components in order ([quick-mcp
CMP-3][components], CMP-9): `WorkspaceStoreComponent`, which binds kubed-mcp's Redis client into a
Redis workspace store that has none, and the same client into a Redis temp secrets' store that has
none (SEC-79), and then moves the records kept in the old shape (WS-90),
and `GridComponent`, which starts nothing. The
server's own lifespan then starts, in order, control, the bus, the monitor and the collector. Nothing is
listening for a call before all of it has run. The stop is the reverse: the server's own lifespan,
whose stop of the controls releases every pending grant, then the components.

**RUN-5.** These stop the boot, with no listener, each with one line, `selenium-flow: <message>`
on stderr, and the exit code of RUN-38: a `ConfigError` from the load or from the build, code 2
(CFG-32, CFG-33, CFG-62, FILE-51, WS-46); a Redis that `store.engine: redis` names and the
lifespan cannot reach, code 1 (CFG-34); and a `plugin/` folder that `add_plugin` refuses, code 1
(PLG-7). A skill that does not load (PLG-16), a missing
admin UI build (the page answers a placeholder) and an unreachable Grid do not stop it.

**RUN-6.** A `selenium-flow` given no `transport` serves `stdio`, kubed-mcp's default (CFG-37).
Over `stdio` the same build and lifespan run with no HTTP listener, no probes and no admin routes,
and the caller's workspace is `stdio` (WS-1).

**RUN-38.** `selenium-flow` exits with the `Cli`'s codes ([quick-mcp CLI-7][cli]). A failure with
a code of 1 or 2 is one line, `selenium-flow: <message>` on stderr, unless it is unexpected.

| Code | When |
|---|---|
| 0 | the command finished: `serve` stopped cleanly, or `--help`, `--version`, `schema` or `check` printed |
| 1 | a `Refused`: a `plugin/` folder that cannot be served (PLG-7) or a store that cannot be reached (CFG-34); or anything unexpected, which writes its traceback instead of the one line |
| 2 | every `ConfigError` (CFG-32): an unknown key, an unknown flag, and the checks of CFG-29, CFG-33 and CFG-62; and a stray positional, as `unknown command '<word>'; the commands are …`, or an argument given to `schema`, as `schema takes no arguments` |
| 130 | Ctrl-C |

## The probes

**RUN-7.** `/health`, `/started` and `/ready` are kubed-mcp's probes, answered at the root only
and from what the components report ([quick-mcp HLT-3][health] to HLT-6). No copy of a probe
answers under `server.route_prefix`: `{prefix}/health` is a 404. `/info` is this server's own
route, and answers at the root and under the prefix. All four are open to everyone (AUTH-5,
SURF-34). What each tracks:

| Route | Tracks | Answers |
|---|---|---|
| `/health` | nothing: the process answers | 200 `{"status": "ok", "name", "version", "components"}`, where `components.grid` is `GridComponent.health`'s `GridHealth`: `grid`, the Grid's address without credentials, and `workspaces`, `memory` or `redis`; and `components.store` is kubed-mcp's `{"engine", "prefix"}`, `store.engine` and `mcp.store_prefix` |
| `/started` | whether every component has started | 200 `{"status": "started"}`, or 503 `{"status": "starting"}` until then |
| `/ready` | the Grid, through `GridComponent.ready`: whether `GET /status` shows a node that can serve, and the session count of `POST /graphql` (GRID-13), asked off the event loop; and on the `redis` engine the store, which kubed-mcp pings | 200 `{"status": "ok", "components": {"grid": {"status": "ok", "detail": "<n> browsers on the Grid"}}}`, with `"store": {"status": "ok", "detail": null}` beside it on `redis`; or 503 with `components.store` `failed` and `raised StoreUnavailable` when Redis cannot be reached, or `timed out after 5s`; or 503 `{"status": "failed", ...}` with `components.grid` `failed` and its `detail`, `the Grid has no node up` or the fault without the Grid's credentials; or 503 `{"status": "failed", "components": {}}` until every component has started |
| `/info` | nothing: the process's identity | `name`, `version`, `mount`, `mcp`, `grid` without credentials, `workspaces` (the store's kind) |

kubed-mcp gives each `ready()` 5 seconds, and a timeout is `failed`; it reuses an answer for 2
seconds. They are its health built-in's defaults, which this server does not change: no setting
moves them, and `HEALTH_READY_TIMEOUT` and `HEALTH_READY_TTL` stop the boot (CFG-62, [quick-mcp
HLT-5][health], HLT-9). `/health` also carries the reports of kubed-mcp's other built-ins, such as
`components.telemetry`. The store reports on every engine and is asked by `/ready` on `redis` only
(quick-mcp HLT-10): that ping reaches the Redis the workspace store keeps its records in, and the
workspace store itself is not asked. `/health`'s `version` is `/info`'s, the installed
`kubed-selenium-flow`'s, read off the `distribution=` `SeleniumMCP` hands `QuickMCP`
(`names.DISTRIBUTION`). `/ready` does not ask the data directory or the inbox.

## Stopping

**RUN-8.** SIGTERM and SIGINT are uvicorn's, run by `QuickMCP.run`. When a stop starts, kubed-mcp
ends every open `subscriptions/listen` stream, and uvicorn stops accepting connections and gives
the calls in flight up to `server.graceful_timeout` seconds, 15 by default (CFG-37), before the
lifespan's exit runs ([quick-mcp APP-15][app]). The admin event stream and the capture tail end
themselves within 1 s of it.

**RUN-9.** The exit runs in this order:

1. Control releases every pending grant, and every waiting control read answers with the value as it
   stands (LIVE-44).
2. The collector stops.
3. The tunnels close with `1001 the server is stopping`.
4. The monitor closes every BiDi connection cleanly.
5. The bus delivers what it queued and stops.
6. The secret scrubber stops its threads.

**RUN-10.** The exit waits for:

- a recording being filed: a move in progress finishes and marks its note;
- note writes in flight;
- the closing handshake of each BiDi connection;
- what the bus had queued.

It does not wait for a call running on a worker thread beyond `server.graceful_timeout`, a Grid
command in flight, or the live viewers. No browser is quit: every browser stays on the Grid until
its caller, the admin or the Grid's reaper ends it. Nothing is flushed to the store, because every
write is already durable.

## What survives a restart

**RUN-11.** A restart keeps what is on a disk or in Redis and loses the rest:

| What | Memory store | Redis store |
|---|---|---|
| Workspace records: settings, page, history, site data, saved reopen notice | lost | kept, for the lifetime WS-9 and WS-94 give |
| Browsers on the Grid | alive, but nothing names them until the Grid reaps them | alive; the next call binds to its workspace's browser |
| Pointer positions | lost | kept |
| Flows, kept files, screenshots, recordings, recording notes under `data.dir` | kept | kept |
| Signed links | valid until their `exp` while the token is unchanged | same |
| Keep-alive pings | none: no record names a browser to keep | resume at the workspace's next call (WS-36) |
| A recording still owed | rebuilt from its note (FILE-55) | same |
| MCP transport sessions, capture buffers, held BiDi connections, live tunnels, control episodes, turns, monitor watches, the secret scrub's origins and forms, every cache | lost | lost |

## Concurrency

**RUN-12.** One event loop, the one uvicorn runs, and a pool of worker threads. Where each part
runs:

| Part | Runs on |
|---|---|
| The three probes and `/info`, the admin event stream, the capture tail, the live view's sockets, the admin broadcast | the loop; `GridComponent.ready`'s Grid requests and `WorkspaceStoreComponent`'s move (WS-90) on worker threads |
| The `async` tools (`run_flow`, `save_flow` and `show`) and the async routes | the loop, handing every blocking step to a worker thread |
| The MCP middleware | the loop |
| The event bus's fan-out and every subscriber's handler | the loop |
| The session monitor's task, its listing and ping timers | the loop; each `GET /status` and each ping on a worker thread |
| Every BiDi connection: the reader, each subscriber's drain task | the loop |
| Capture's buffers, filled from BiDi events | the loop; reads from worker threads |
| Control's grant poll (every 0.1 s), the tunnels, the page follower | the loop |
| The recording collector's task | the loop; its disk work on worker threads |
| The Grid gauge's read (RUN-33) | the metric reader's thread, or the scrape's; never the loop |
| Every sync tool (the browser actions) and the body of every action route | a worker thread |
| `Workspaces`, the actions, the Grid client, the stores, file I/O, flows | the calling worker thread |
| The scrub of a resource read | a worker thread |
| Secret catalogue reads for the scrub | the `secret-scope` pool: 4 threads |

**RUN-13.** FastMCP's sync tools and Starlette's routes share anyio's default limiter: 40 worker
threads, not raised (WS-58). The Grid's pools are sized to it (GRID-6). The scrubber's pool is the
only private pool. A private event loop thread is started for a BiDi channel only when no loop is
running at all (a test or a script).

**RUN-14.** The locks, and what each guards:

| Lock | Guards |
|---|---|
| A session's turn (`locks.driving`) | One call at a time on a browser (WS-39) |
| A memory-store key's lock; Redis `WATCH` | A compare-and-set of one record (WS-10) |
| The scrubber's lock | Its per-workspace entries and builds in flight; never held while the catalogue, capture or a callback is called |
| The origin tracker's lock | A workspace's current origin |
| Capture's lock | Every buffer, held session and pending queue; nothing slow runs under it |
| The monitor's two locks | The ended-session memory and the in-flight call counts |
| The flow store's hints lock; the parse cache's condition | The hint cache; the parsed-document cache (FLOW-54) |
| The collector's notes lock; each tunnel's output lock (asyncio locks on the loop) | Note reads against sweeps; a tunnel's writes to the viewer |

**RUN-15.** The rule for crossing between them:

- A worker thread reaches the loop with `run_coroutine_threadsafe` and blocks for the result, with a
  bounded timeout, or hands it a callback with `call_soon_threadsafe`. Waiting from the loop's own
  thread would deadlock and raises.
- The loop reaches a worker with `anyio.to_thread.run_sync` or `run_in_threadpool` for anything that
  blocks: a Grid request, a disk read, a store call, a catalogue read.
- Code on the loop never blocks. An `async` tool or route calls no Grid client method and no store
  method directly.
- A bus handler runs on the loop, must not block, and answers with a post, not a wait (WS-29).
- A threading lock is never held across an await, and none is held while calling code that takes
  another.
- A sync tool that drives a browser holds a worker thread for its whole turn, queueing included.

## Data

**RUN-16.** Everything on disk. The paths under `<data>` and `recording.dir` exist only when
`data.dir` is set, no folder has a cap, and a folder goes only as FILE-5 says.

| Path | Holds | Owner |
|---|---|---|
| the config file; each `secrets.dirs` entry; `live.password_file` | read-only inputs: YAML; a directory per secret with one file per key; the Grid's VNC password | CFG-16, SEC-3, LIVE-6 |
| `/tmp/selenium-flow-*` | an upload's staging copy, removed after the call | FILE-21 |
| `<data>/workspaces/<workspace>/flows/<name>.yaml` | a saved flow, UTF-8 YAML; the shared library is workspace `global` | FLOW-13 |
| `<data>/workspaces/<workspace>/files/<name>` | Files: a print, a kept file | FILE-4 |
| `<data>/workspaces/<workspace>/screenshots/<name>` | a PNG | FILE-16 |
| `<data>/workspaces/<workspace>/recordings/rec-YYYYMMDD-HHMM.mp4` | a filed recording | FILE-59 |
| `<data>/workspaces/<workspace>/recordings/.pending/<gridId>.json` | a note: `opened`, `ended`, `browser`, `filed` or `dropped` | FILE-55 |
| `recording.dir`, default `<data>/recordings` | the inbox the operator's transport fills; the server files from it and never cleans it | FILE-49 |

**RUN-17.** A flow document is written to a hidden temporary file beside its target and renamed
over it, so a reader sees the old document or the new one. A file the server makes is created
exclusive, and takes the next free name (FILE-9). A listing skips names starting with a dot, links
and anything that is not a regular file (FILE-11).

**RUN-18.** Everything in Redis, and nothing else is written there:

| Key | Holds | Expiry | Owner |
|---|---|---|---|
| `<store prefix>:workspace:<workspace>` (by default `selenium-flow:workspace:<workspace>`) | the workspace record, one JSON object | WS-9, WS-94 | WS-7 to WS-11 |
| `<store prefix>:workspace:<workspace>/<session>` | a session's record, one JSON object | WS-87 | WS-7, WS-87 |
| `<store prefix>:workspace:pointer:<Grid session id>` | the pointer's last position, a JSON `[x, y]` | `workspace.ttl` | ACT-24 |
| `<store prefix>:workspace:tabs:<Grid session id>` | the browser's tabs: their ids and window handles, the current one and the next id, one JSON object | `workspace.ttl` | ACT-46 |
| `<store prefix>:secrets:temp:<scope>:<name>` | a temp secret's record, one JSON object, its values sealed or plain | its own, SEC-81 | SEC-79 |
| `<store prefix>:secrets:temp-gen:<scope>`, `…:temp-index:<scope>`, `…:temp-scopes` | a scope's counter, a scope's names, the workspaces holding one | `MAX_TTL` from the last add, move or use (the counter also from a delete) | SEC-79, SEC-82 |

The store prefix is kubed-mcp's `mcp.store_prefix`: `store.prefix`, else the server's name,
`selenium-flow` ([quick-mcp STO-21][store]). The workspace keys add `workspace:`
(`WORKSPACE_NAMESPACE`), so nothing kubed-mcp's own store writes under the same base meets them,
and the temp secrets' keys add `secrets:`. Listing the records skips the `pointer:` and `tabs:` names (WS-10). The database and the
connection are the `redis` section's, `redis.db` defaulting to 0 ([quick-mcp RDS-2][redis]).

**RUN-19.** What is neither on disk nor in Redis is process memory, gone at a restart, and
listed in the last row of RUN-11. The owners: capture buffers and held connections (CAP-32), control
episodes (LIVE-14), the secrets catalogue's listing cache (SEC-8) and its workspace parts (SEC-33),
the parsed flow cache (FLOW-54), and, with `store.engine` `memory`, the temp secrets (SEC-79).

## Packaging

**RUN-20.** The distribution is `kubed-selenium-flow`, versioned from git tags by `setuptools_scm`
(`/info` reports it), for Python 3.11 to 3.15 and MIT licensed. Its one console script is
`selenium-flow`, `kubed.selenium_flow.main:cli` (RUN-2), which `python -m kubed.selenium_flow`
runs too. It serves `stdio` unless `transport` names an HTTP transport, and then listens on
`0.0.0.0:8000` unless configured (CFG-37).

**RUN-21.** The optional extras are `redis` (kubed-mcp's `store` extra, which the `tasks` extra
already pulls in, kept so `kubed-selenium-flow[redis]` still installs), `telemetry` (kubed-mcp's
telemetry packages, needed only for a signal `telemetry` switches on; RUN-30), `build` and `test`.
Every install therefore has the `redis` package. The runtime dependencies are the behavioural
contract: `kubed-mcp` 0.16 with its tasks extra, the shared platform that brings FastMCP 4 and loads
the config (PROT-41), Selenium 4, `websockets`, `watchfiles` (the recording inbox), `cryptography`
(VNC's DES), `cachetools`, `pyyaml`, `python-multipart`, `sse-starlette` and `requests`.

**RUN-22.** The wheel holds the `kubed.selenium_flow` packages and three trees that are not Python:
the page JavaScript, `js/*.js` in the checkout, installed as `kubed/selenium_flow/core/js` and read
by name; `plugin/` in the checkout, installed whole, `.claude-plugin/plugin.json` included, as
`kubed/selenium_flow/mcp/plugin`; and the built admin UI, `kubed/selenium_flow/http/static/*`. The
UI is built from `ui/` by `npm run build`, which writes to that folder (gitignored). A wheel built
without it installs and runs, and the UI's URL answers a placeholder.

**RUN-23.** The image has three stages:

1. A Node stage builds the UI once on the build host.
2. A Python 3.15 stage installs the runtime dependencies and the `redis` and `telemetry` extras
   into a virtualenv at `/opt/venv`, installs the project, copies the UI into the package and
   removes `pip`.
3. The runtime stage is Python 3.15 slim. It copies `/opt/venv` to the same path, checks at build
   that the server, `pyroscope` and the OpenTelemetry SDK import, sets `SERVICE_REPOSITORY` to
   `https://github.com/kubed-io/selenium-flow` and `SERVICE_GIT_REF` to the `GIT_SHA` build
   argument, which build-image sets and a local build leaves empty, and sets `EXPOSE 8000`,
   `USER 65534` (numeric, so a kubelet can verify non-root) and `ENTRYPOINT ["selenium-flow"]`,
   with no `CMD`.

The runtime stage also sets `TRANSPORT=http`, so the image serves HTTP whatever command it is given;
a config file's `transport:` loses to it, while `-e TRANSPORT` and `--transport` win (CFG-37). No
host or port is baked into the environment, so a config file's `server.host` and `server.port` are
not shadowed by an env var. The image holds no browser and is built for `linux/amd64` and
`linux/arm64`.

**RUN-24.** The image runs unprivileged and may run with a read-only root, so `/tmp` must be
writable for uploads, and `data.dir` and `recording.dir` must be writable by uid 65534 when set.
The start checks that `recording.dir` is readable, writable and searchable, and that `data.dir`
can be read (CFG-33); a `data.dir` the process cannot write fails at its first write.

## Limits

**RUN-25.** Every cap, timeout and size bound in the server, with the requirement that owns it. A
value with a config key is the key's default. A cap written in two areas is listed once, under its
owner.

| Limit | Value | Config key | Owner |
|---|---|---|---|
| Worker threads for sync tools and routes | 40 | none | WS-58 |
| Scrub catalogue pool; wait for a read | 4 threads; 10 s | none | RUN-12; SEC-41 |
| Grid pools; plain request; idle-timeout read and ping | 40 each; 30 s; 5 s | none | GRID-6, GRID-14 |
| BiDi socket: open, reply, ping, frame | 5 s, 5 s, 20 s, 16 MiB | none | GRID-2, GRID-6 |
| BiDi subscriber queue | 1000 events, 32 MiB | none | CAP-17 |
| Monitor attach | 15 s | none | CAP-6 |
| Grid gauge read | 5 s, no retry | none | RUN-33 |
| Workspace record lifetime | 86400 s | `workspace.ttl` | WS-9 |
| Redis update retries | 10 | none | WS-10 |
| Bus subscriber queue; ended-session memory | 1000; 4,096 ids | none | WS-29; WS-27 |
| Monitor listing tick; default node window | 30 s; 300 s | none | WS-31; WS-21 |
| Keep-alive window | 900 s, 0 to 3600 | `session.keep_alive` | WS-35 |
| Keep-alive ping interval | `max(60, min(0.8 t, t - 60))`; 240 s | none | WS-37 |
| History | 100 origins | none | SITE-43 |
| Site data snapshot | 1,000,000 bytes | none | SITE-8 |
| Capture buffer | 1000 console rows, 1000 requests, 256 workspaces | none | CAP-33, CAP-35 |
| Capture lifetime | 10800 s, at least 60 | `capture.ttl` | CAP-36 |
| Capture pending while secrets load | 200 events a context, 32 MiB, 10 s | none | CAP-60 |
| Request headers kept | 32, 16,384 bytes; names 256, values 4096 | none | CAP-65 |
| Network body: refused unasked; cut to | 8,000,000 bytes; 100,000 bytes | none | CAP-70; CAP-73 |
| Console text cut to | 4096 characters | none | CAP-19 |
| HTTP body: JSON; multipart upload | 1 MiB; 64 MiB | none | SURF-35 |
| `show` result | 100,000 characters | none | SURF-30 |
| Wait for an element; for a dialog | 30 s; 10 s | the `wait_timeout` argument | ACT-8 |
| Wait for a keystroke's navigation; for a title | 2 s; 1 s | none | ACT-13; ACT-14 |
| Pointer glide | 6 to 40 steps | none | ACT-23 |
| Pointer position lifetime | `workspace.ttl` | none | ACT-24 |
| Paste | 10,000 characters | none | LIVE-37 |
| Live view: presence; grace; handshakes; client message | 10 s; 30 s, at least 15; 15 s; 1 MiB | `live.grace` | LIVE-12; LIVE-8; LIVE-10 |
| Progress heartbeat | 15 s | none | SURF-24 |
| Control grant poll; pages followed for | 0.1 s; 15 s | none | LIVE-18 |
| File link lifetime; expiry step | 3600 s, at least 60; 600 s | `link_ttl` | AUTH-24 |
| JWT `nbf` leeway; JWKS refetch floor | 60 s; 60 s | none | AUTH-11; AUTH-14 |
| Admin list: tick; refresh bound; fallback poll; stream beat | 2 s; 30 s; 30 s; 20 s | none | UI-34, UI-35 |
| File name | 1 to 255 characters | none | FILE-10 |
| Flow document; flow name; run; flows named in a result | 1 MiB; 64 characters; 120 s; 10 | none | FLOW-4; FLOW-4; FLOW-33; FLOW-25 |
| Parsed-flow cache | 4 MiB of YAML | none | FLOW-54 |
| Recording: wait; poll; settle; idle filing | 600 s, at least 30; 1000 ms, at least 200; 10 s; 60 s | `recording.wait`, `.poll`, `.settle` | FILE-50; FILE-58 |
| Secrets catalogue cache; workspace parts | 30 s; 1024 | none | SEC-8; SEC-33 |
| Skill name; description | 64; 1024 characters | none | PLG-10 |

## Browsers

**RUN-26.** Every place the code branches on the browser, with the requirement that owns it.
Behaviour not listed is the same on both. `tests/test_browser_choice.py` is the one test module
that runs the cases on both.

| Where | Chrome | Firefox | Owner |
|---|---|---|---|
| Headless flag | `--headless=new` in `goog:chromeOptions.args` | `-headless` in `moz:firefoxOptions.args` | SET-25 |
| Vendor block the server always sends | args `--no-sandbox`, `--disable-dev-shm-usage`; four prefs | five prefs: the download folder (two), no ask for download types, PDF viewer off, no password manager | SET-28, SET-49 |
| Certificates | `acceptInsecureCerts` sent explicitly | the same, because Selenium's Firefox default accepts all | SET-26 |
| Options class of an open | Chrome's | Firefox's, so Selenium picks its connection | GRID-7 |
| Download scratch names | `.crdownload`, a hidden `.com.google.Chrome.*` | `.part` | FILE-7 |
| Unresolved host | `net::ERR_NAME_NOT_RESOLVED` | the `dnsNotFound` error page, whose text quotes the URL | ACT-18 |
| Script timeout | the text `script timeout` | `Timed out after N ms`; the server keys on the command, not the text | SET-42 |
| Node or page crash | `session deleted because of page crash`, `tab crashed` | only the hub's `Unable to execute request for an existing session` | GRID-15 |
| A character outside the BMP | ChromeDriver's refusal is matched and said | no refusal is matched | LIVE-38 |
| Navigation after Enter | pre-submit page read 2 of 6 times | 6 of 6; one settle for both | ACT-13 |
| Console replay on a new subscriber | the last 100 entries a context, aligned | none | CAP-14 |
| Request timing clock | `timeOrigin` is the epoch, timings relative | `timeOrigin` 0, timings epoch; one formula | CAP-24 |
| A body larger than the socket | one frame past 16 MiB closes the socket | an event fans out to every socket, so a too-large frame may not be the reply | CAP-71 |
| `SameSite=None` without `Secure` | refused by the browser, so restored as `lax` | the same conversion is applied | SITE-30 |
| HTML5 drag and drop | completed by the drag | not completed | none: the `drag` tool description only |
| MHTML print | exists, never offered | none | FILE-18 |

## Behind a gateway

**RUN-27.** The server has no gateway-specific behaviour, and being reached through one is a
deployment choice. It reads the workspace from `Sf-Workspace`, `X-Workspace` or `?workspace=`
whoever set them (WS-1), verifies a JWT a gateway forwards (AUTH-11), reads no `X-Forwarded-*`
header, builds links from `server.public_base_url` and `server.route_prefix`, and registers no
protected-resource metadata route, which is the gateway's or the issuer's to serve.

## Telemetry

**RUN-28.** The `telemetry` section is kubed-mcp's built-in `TelemetrySettings` ([quick-mcp
TEL-2][telemetry], TEL-3), loaded and read by kubed-mcp, with no subclass here. Its environment
names and flags are kubed-mcp's, `TELEMETRY_*` and `--telemetry-*`, and follow CFG-3, and an
unknown key stops the boot. `telemetry.tags` is a JSON object (CFG-7), and `telemetry.profiles` is
sensitive (CFG-40).

**RUN-29.** With no `telemetry` setting every signal is off. `telemetry.profiles` pushes CPU and
allocation profiles to that Pyroscope address under the service name `selenium-flow`, or
`OTEL_SERVICE_NAME` when it is set (TEL-7, TEL-8). `telemetry.otel` runs OpenTelemetry,
configured by the standard `OTEL_*` variables (TEL-11, TEL-12). The signals start before the
server serves and stop after its lifespan ends (TEL-5).

**RUN-30.** The packages are the `telemetry` extra, which the image installs and a plain install
does not. A signal switched on without its package logs one warning naming the extra, and the
server serves without it; telemetry never stops the server (TEL-4, TEL-6).

**RUN-31.** Profiles carry `namespace` and `pod` labels when `POD_NAMESPACE` and `POD_NAME` are
set, which a deployment sets from the downward API, and each `telemetry.tags` key, which wins
over them (TEL-9). They carry `service_repository` and `service_git_ref` from
`SERVICE_REPOSITORY` and `SERVICE_GIT_REF`, which the image sets (RUN-23); an empty one is left
out, and a `telemetry.tags` key of the same name wins (TEL-25). kubed-mcp reads these variables and
`OTEL_*`; the server's config reads none of them (CFG-14).

**RUN-32.** With `telemetry.otel` on, calls are recorded on `selenium_flow.call.duration`, a
histogram in seconds (WS-28's `duration`), by the `metrics` subscriber (WS-29). Every MCP tool is
recorded and none is exempt; so is every flow step, and over HTTP every call that takes a turn (the
commands `Workspaces.act` serves, the bound write `secrets.perform_write` and the admin's paste) and
the browser's open and end. A call that takes a turn is recorded from its turn's start
(`Calls.begin`) to `Calls.end`, and its duration is its own time inside that turn, so one that fails
before it (no browser open, a session that cannot be resolved, a reopen that fails, arguments
refused) is not recorded. A call that takes none (`open_session`, `end_browser`,
`show`, `keep_file`, `save_flow`, `run_flow`, `delete_flow`) runs inside `Calls.timed` and is
recorded from the start of its body, so arguments FastMCP refuses are not recorded either; its
duration is the whole body, a Grid wait included. `run_flow` is one `mcp` call beside its steps'
`flow` calls. The admin's End is not a call and is not recorded. Its attributes are exactly
`selenium_flow.tool`, `selenium_flow.surface` (`mcp`, `http` or `flow`), `selenium_flow.outcome`
(`ok`, `4xx` or `5xx`) and `selenium_flow.browser`; never the workspace, the session key or a Grid
id. Its buckets are those of `mcp.server.operation.duration`: 0.01, 0.02, 0.05, 0.1, 0.2, 0.5, 1, 2,
5, 10, 30, 60, 120 and 300 s. Its count is the call count. A call refused because a person holds the
browser is not recorded, nor is a call cancelled before it ends; the steps a cancelled run already
ran keep their `flow` points.

**RUN-33.** With `telemetry.otel` on, a gauge reports the Grid: `selenium_flow.grid.slots` by
`selenium_flow.browser` and `selenium_flow.slot.state`. A slot is `busy` while it holds a session,
and `free` while it holds none on a node that is up and below its `maxSessions` (GRID-12), no more
of them than the node has room for; other slots are not counted. After a successful
read, both states are reported for each browser this server opens (`BROWSERS`) and each browser
a slot names, 0 included, so a missing series means the Grid was not read. One collection reads
`GET /status` once, briefly and without a retry (GRID-2), on the metric reader's thread, and a
collection on the event loop reads nothing. Once the server stops, a collection reads nothing. A
read that fails observes nothing, is logged by type once a streak, and never raises. Every replica reports the
same Grid, so a dashboard takes the `max` of it, never the `sum`.

**RUN-34.** With `telemetry.otel` on, every call RUN-32 records is a span, `call <tool>`, from the
call's start to its end, a child of the context current as it runs: FastMCP's `tools/call` span over
MCP, the route span (RUN-35) over HTTP, and the run's context for a flow step. A call that takes a turn
starts its span at `Calls.begin` and ends it at `Calls.end`. A call that takes none has its span
made when it ends, with its start time, so a refused one has none. It is never made current, so a
run's steps are its siblings, not its children. It carries `selenium_flow.workspace`, the workspace
and never a session's name, `selenium_flow.sub_session`, whether the session is not first in its
workspace's list, `selenium_flow.tool`,
`selenium_flow.browser`, `selenium_flow.surface` and `selenium_flow.outcome`. A failed call's span
has status ERROR with no description and `error.type`, the exception's class name, and records no
exception. A span that fails is logged by type and never fails the call.

**RUN-35.** With `telemetry.otel` on, every HTTP request is one server span named
`<method> <route template>` (ERR-29), with `http.request.method`, `http.route` and
`http.response.status_code` and nothing else of the request. A method outside the nine HTTP
defines is `_OTHER`. A path no route serves is named by its method alone, without
`http.route`. The span continues the trace the request's
`traceparent` names, and a 5xx, or a request that raised, has status ERROR. `/mcp`, the three
probes, `/info` and WebSockets have none, at the root and under `server.route_prefix`
(`tracing.PROBES`).

**RUN-36.** The instruments and spans are the scope `kubed.selenium_flow` with the package's
version, and go where kubed-mcp's OpenTelemetry sends them (RUN-29): pushed over OTLP, or, with
`OTEL_METRICS_EXPORTER=prometheus` and `OTEL_EXPORTER_PROMETHEUS_HOST=0.0.0.0`, scraped from
the exporter's own port, 9464, not the server's. With `telemetry.otel` off none is made.

**RUN-37.** `.pyroscope.yaml` at the repository root maps a profiled frame to its source:
`kubed/selenium_flow` to this repository's paths, and kubed-mcp, fastmcp-slim and the standard
library to their own repositories at the versions the image installs. It is written by
`python -m kubed.mcp.pyroscope --write kubed-selenium-flow` run in the image, and `--check`
compares a file with what the image writes (TEL-26, TEL-27). A new base image, kubed-mcp or
fastmcp-slim release can leave it stale; it is regenerated and committed then. It is never in
`.dockerignore`: a tracked file left out of the build context makes `setuptools_scm` version the
image as a dirty tree (RUN-20).

[cli]: https://github.com/kubed-io/quick-mcp/wiki/cli
[telemetry]: https://github.com/kubed-io/quick-mcp/wiki/telemetry
[app]: https://github.com/kubed-io/quick-mcp/wiki/app
[components]: https://github.com/kubed-io/quick-mcp/wiki/components
[health]: https://github.com/kubed-io/quick-mcp/wiki/health
[store]: https://github.com/kubed-io/quick-mcp/wiki/store
[redis]: https://github.com/kubed-io/quick-mcp/wiki/redis
