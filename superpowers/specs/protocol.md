# Protocol

The server is an MCP server first: a client reaches every browser action, resource, prompt and app
through it. The area files say what each tool and resource does. This area holds what they share:
which generations of the protocol the server speaks and how it tells them apart, the stack it is
built on and why its versions are held, how a call that waits runs as a task, how tools are
annotated, how the instructions a client reads at connect are built, what the MCP App is, and which
facts about a client change what the server shows it.

## Use cases

- A client that opens with `initialize` and a client that opens with `server/discover` both connect
  to `/mcp`, each gets instructions fitted to it, and each reads the same tools.
- A client that supports tasks calls `await_control` and polls it, while one that does not gets a
  call that returns after a cap and says to call again. *(to be removed: a refusal for control
  names `workspace://current/control?wait=60s`, which any client reads, LIVE-43, LIVE-44)*
- A client reads `readOnlyHint` and `destructiveHint` to decide whether to ask its user first.
- A host that renders MCP Apps is offered `show`; any other client never sees it.
- An engineer moves the server to a new FastMCP major and a contract test names the assumption that
  broke.

## Neighbours

**PROT-1.** How tools, resources and prompts are listed and shaped per caller, the headers and
parameters that name a workspace or switch resources off, and the `show` result are in
[surfaces.md](surfaces.md) (SURF-8 to SURF-30). The skill, the prompts and the Skills and agents
extensions are in [plugin.md](plugin.md). The wait itself, `await_control`, is in
[live-view-and-control.md](live-view-and-control.md) (LIVE-28 to LIVE-34, *to be removed*; LIVE-43 to
LIVE-46 *proposed*). Failures and their
wording are in [errors-and-logging.md](errors-and-logging.md). Startup, shutdown and the
concurrency map are in [runtime.md](runtime.md), and the Grid contract is in [grid.md](grid.md).

## Two generations of the protocol

**PROT-2.** The server answers two generations of MCP on one endpoint, `{prefix}/mcp`. A client of
the older generation (the 2025 revisions) opens with `initialize`, and the server holds what the
client said in the transport session. A client of the `2026-07-28` generation opens with
`server/discover`, has no handshake, and puts its identity in the `_meta` of every request. The
server does not pick a mode: it reads the places each generation uses.

**PROT-3.** How a client's name, its `clientInfo.name`, is read from either generation:
[quick-mcp DLV-14][delivery]. This server does not read it.

**PROT-4.** Where kubed-mcp reads a client's `clientInfo` for its table of known clients, on
`initialize`, on `server/discover` and on every other request: [quick-mcp DLV-14][delivery], DLV-15.

**PROT-5.** The extensions in play, each named by its identifier:

| Identifier | Declared by | Where it is specified |
|---|---|---|
| `io.modelcontextprotocol/skills` | The server, with `skills/list`, `skills/get` and `resources/directory/read` | PLG-17 |
| `io.modelcontextprotocol/agents` | The server, with `agents/list` and `agents/get` | PLG-31 |
| `io.modelcontextprotocol/tasks` | The tasks extension, which carries long calls | PROT-11 to PROT-20 |
| `io.modelcontextprotocol/ui` | The client, when it renders MCP Apps | PROT-32 to PROT-35 |

**PROT-6.** FastMCP declares a registered extension in the `server/discover` result and leaves it
out of the `initialize` result. kubed-mcp's `AdvertiseLegacyExtensions` middleware adds the skills
and agents extensions to `initialize` (quick-mcp SKL-22), so a client of the older generation learns
the methods exist. The methods of each answer any caller.

**PROT-7.** Over stdio the same server answers, no request headers exist, and the caller is named
`stdio` (SURF-15).

## The stack

**PROT-8.** The server is one `QuickMCP` (kubed-mcp, quick-mcp APP-2), named `selenium-flow`,
which is its `serverInfo.name` and the namespace of its skill (PLG-14). `create_app` in
`server.py` builds a `SeleniumMCP`, which builds it first, as a `SeleniumQuickMCP`, the `QuickMCP`
subclass that carries the server as `selenium`:
`SeleniumQuickMCP(SERVER_NAME, distribution=DISTRIBUTION, loaded=…, header_prefix="Sf", ...)`
from the config the `Cli` loaded (CFG-8), or, built in code, with `sections=SECTIONS` in place of
`loaded`, loading the config itself (CFG-15). `SERVER_NAME` is `selenium-flow` (`names.py`, the
one spelling of the namespace), `DISTRIBUTION` is `kubed-selenium-flow`, the installed
distribution whose version `/health`, `/info` and the OpenAPI document report (RUN-7), and
`header_prefix` the server's spelling of kubed-mcp's delivery headers (SURF-13). The instructions
and the lifespan are passed through to FastMCP, and no `auth=`: the auth is set once the doors are
built, as `mcp.auth = self.doors.mcp`. It has three components of this server's, a
`WorkspaceStoreComponent`, a `GridComponent` and the tasks component, `waiting.tasks_component()`
(quick-mcp APP-2, CMP-2), which start after kubed-mcp's built-ins (RUN-4); the first two feed the
probes (RUN-7). They are the three a call of `main.cli` builds, which its `Cli` loaded the config
with (RUN-2), or, built in code, the server's own three. The server binds the first two to itself;
the tasks component takes no server and is not bound. `serve` runs it with the `SeleniumMCP`'s
`run()` (RUN-2), and `QuickMCP.run` reads the transport off the config's top and the host and port
off its `server` section (quick-mcp APP-7, APP-8; CFG-37). The
browser actions' `Actions` is built in `server.py` and registered as the container's singleton,
`mcp.singleton(Actions, instance=...)` (quick-mcp DI-17); each tool that acts through it takes it as
a keyword-only `actions: Inject[Actions]`, which is not in its input schema (quick-mcp DI-14).
An action declared without it, or with a bare `actions: Actions` that the schema would show, stops
the server at registration. The HTTP routes, the flow runs,
the workspaces and the admin hold the same instance, handed to them at build, so overriding
`Actions` in the container reaches the tools alone.

**PROT-41.** The dependency is `kubed-mcp[tasks]` at quick-mcp's `issue-176` commit `2527299`, Epic
11, until Dr K releases it; it is then `>=X.Y.0,<X.(Y+1)` for that release, held within one minor
because a 0.x minor may break. The `redis` and `telemetry` extras carry the same pin, and
`test_packaging` holds the three equal. It has resource libraries (`Library`, `collection`, `item`,
`Entry` with `meta`, `NotFound` with a reason, `QuickMCP.add_library`; [quick-mcp RES-2][resources]
to RES-14, RES-22 to RES-25), whose `ResourceContent` and `ResourceResult` the server imports
through the facade (SURF-49). It brings FastMCP `>=4.2.7,<5`, which resolves a `resources/read` URI
before the middleware runs, so a templated read's URI reaches the middleware percent-encoded
(ERR-19). It has the built-in `server`, `logging`, `redis` and `store` sections and the top-level
`transport` (quick-mcp CMP-9, CMP-10), `server.openapi` (quick-mcp OAS-16; with it on, a server's
own route on one of its paths fails the start, quick-mcp OAS-11, CFG-45), `Component` and the probes
it answers from components, the store's report among them (quick-mcp CMP-2, HLT-3 to HLT-6, HLT-9,
HLT-10), `kubed.mcp.redis.Redis` (quick-mcp RDS-5) and `mcp.store_prefix` (quick-mcp STO-21). It
provides `kubed.mcp.tasks.TasksComponent` and `heartbeat` (quick-mcp TSK-2, TSK-4, TSK-5, TSK-10,
TSK-11, TSK-14). It has `QuickMCP.websocket_route` and `QuickMCP.get_tool` (quick-mcp APP-13,
APP-14), and its resource tools, `mcp.binary_pointer`, `mcp.instructions` and `header_prefix`
([quick-mcp DLV-6][delivery], DLV-11, DLV-16). Its telemetry leaves a `subscriptions/listen` stream
out of the server spans (quick-mcp TEL-22) and names each OTLP exporter's endpoint on its start
line. It ends an open `subscriptions/listen` stream when a stop signal arrives (RUN-8), and caps the
skills a listing shows (SURF-13). It lists skills on `skills/list` only under `extension` (SURF-16;
quick-mcp DLV-9). A build that rewrites, here one for a gateway's prefix (PLG-74), yields to the
event loop between items, and such builds are made one at a time; a build with no rewriting waits
for none of them, so `/health` and `server/discover` answer while a newly started server builds for
its first clients (quick-mcp PLUG-55). Its profiles carry the image's source (RUN-31; quick-mcp
TEL-25), and it writes the `.pyroscope.yaml` that maps them (RUN-37; quick-mcp TEL-26). It owns the
FastMCP pin, `fastmcp>=4.2,<5` with its `tasks` extra (quick-mcp PKG-9). The package imports nothing
from `fastmcp`, `mcp`, `mcp_types` or `fastmcp_tasks` directly: every FastMCP and MCP SDK name comes
through the `kubed.mcp` facade (quick-mcp FAC-2), and `tests/test_boundaries.py` reads every
module's imports to hold it. What `QuickMCP` does not pass through, the completion handler and
`http_app`, is reached on FastMCP's own server, `mcp.server`, by its public methods only: nothing
touches a private FastMCP name.

**PROT-9.** The bounds are held because the server rests on behaviour the libraries do not
document. What it takes from FastMCP:

| It relies on | Used for |
|---|---|
| Middleware hooks for a tool call, a resource read and a tool listing | The workspace carried to a task, control notices, failure wording, the scrub of reads, the hidden tools |
| Extensions registered on the server | Skills, agents and tasks |
| A tool's `annotations`, `app` and `task` options | PROT-21 to PROT-27, PROT-32, PROT-11 |
| A context that says whether the client supports an extension, whether the call is a background task, and reports progress | PROT-33, PROT-13, PROT-15 |
| A failed tool call raised as a `ToolError` and a failed read as a `ResourceError` or `NotFoundError`, wrapping the original as the cause | ERR-13 |

**PROT-10.** `tests/test_tasks_contract.py` states each assumption about tasks against a toy
server, so an upgrade that changes one fails there by name: a tasked call returns the task stub to
middleware; a client of the older generation runs the tool inline; the worker has the submission's
headers and no request; the worker runs on the server's loop; the tool's result survives
`tasks/get`; the poll interval is one second; cancelling reaches the waiting tool; a task on a sync
function is refused. Of the tasks component it also states that Docket is on `memory://` under a
`redis` store, with the store's settings left as they were; that the worker's poll and Docket's
scheduler are both one second; that `before_drain` releases a waiting task with no server
lifespan; that a task outlives `execution_ttl`; and that a task starts at once.

## Long-running calls as tasks

**PROT-11.** *(to be removed; replaced by PROT-42)* One tool may run as an MCP task: `await_control`. `run_flow` is not a task. It stays a
single call and reports progress while it runs (SURF-24).

**PROT-12.** *(to be removed)* The tool's task mode is `optional` with a poll interval of one second, which a client
that submits a task is told in the task's creation result.

**PROT-13.** *(to be removed)* A call runs as a task only when the client asks for one. A client of the older
generation never does, and a client of the newer generation that does not ask gets the same
blocking call. A client that asks gets a task and polls it with `tasks/get`.

**PROT-14.** *(to be removed)* The blocking call ends by itself after `live.await_cap` seconds and says to call again
(LIVE-34). In a task there is no cap: the work answers when the person hands back, when the
workspace's browser ends, when the server stops, or when the task is cancelled.

**PROT-15.** *(to be removed: the wait is kubed-mcp's)* A waiting call sends a progress notification at once and every 15 seconds after, each
with a value strictly greater than the one before. The message is the tool's own sentence. In a
task it is the status message `tasks/get` reads. A client that sent no `progressToken` gets none,
and a notification that fails to send is logged once, at WARNING, with its type only, and does
not fail the call (kubed-mcp's `heartbeat`, quick-mcp TSK-10, TSK-11).

**PROT-16.** A tool that may run as a task is declared `async`, because FastMCP refuses a task on a
sync function when the tool is registered. The browser actions, `open_session`, `end_browser`,
`keep_file` and `delete_flow` are sync. `save_flow`, `run_flow`, `show` and `await_control` *(to be removed)* are
async.

**PROT-17.** A task's worker has no request, only a snapshot of the submission's headers, so
`?workspace=` and `?session=` never reach it, and its access token comes back without the caller's
principal. The `Carry` middleware writes the caller's workspace into the private header
`sf-carried-workspace`, the session it pins into `sf-carried-session`, and its principal's `kind`,
`subject` and `username` as JSON into `sf-carried-principal`, as the call is submitted, for a tool
whose own task config allows tasks. The worker names the workspace and its pin from those headers
alone, and takes its principal from the last, so its own session and subject are the caller's
(WS-82, WS-84).

**PROT-18.** On every HTTP call, a `sf-carried-workspace`, `sf-carried-session` or
`sf-carried-principal` header the client sent is removed, and a call on a live request never reads
`sf-carried-principal`. A task's worker ignores the snapshot's `Sf-Workspace`, `X-Workspace` and
`Sf-Session`. A request that names no workspace, or names it or its pin twice or in a malformed way,
is refused at submission in the words the tool would use (`Error calling tool '<name>': <message>`),
because the worker could not say why.

**PROT-19.** Tasks run on Docket through kubed-mcp's `TasksComponent`, as `waiting.MemoryTasks`,
always on `memory://`: a task lives in process memory and is lost with the process. It does not
follow `store.engine`, which is kubed-mcp's rule (quick-mcp TSK-14), because a Redis Docket would
hand a dead worker's task to the restarted server, and would keep the request snapshot, the
caller's bearer included, at rest. `MemoryTasks.register` hands kubed-mcp's `register` the store's
settings with the engine set to `memory`, and puts them back. It relies on kubed-mcp 0.10 reading
the engine from `mcp._provided`, and `test_docket_stays_in_memory_under_a_redis_store` fails if
that moves. A stray `FASTMCP_DOCKET_URL` cannot move Docket either, because kubed-mcp passes the
URL in code (`TasksExtension(url=...)`). The worker's poll and Docket's scheduler are both
`check_interval`, one second, set on the live worker by kubed-mcp (quick-mcp TSK-4); FastMCP's
poll default is 50 ms and Docket's tick 0.25 s. A submitted task starts at once, because the
worker's blocking read wakes on the write; the interval bounds only how often an idle worker
turns. A task scheduled for later therefore starts at most a second late. Only Docket's
cancellation listener (every 0.1 s) is fixed in Docket; with the poll and the scheduler it sets
the idle server's floor.

**PROT-20.** Docket's worker waits for the tasks it runs when it stops. A waiter nobody releases
would hold that stop for ever. The tasks component's `before_drain` runs `waiting.release_waiters`,
which takes the server's `Controls` from the container and calls its stop, releasing every pending
grant and every waiter, before the worker drains (quick-mcp TSK-5). The server's own lifespan calls
it again and finds nothing. The rest of shutdown is in `runtime.md`.

## Tool annotations

**PROT-21.** Every tool the server lists declares a display title and the four hints
`read_only_hint`, `destructive_hint`, `idempotent_hint` and `open_world_hint`. MCP's defaults are
read-only false and destructive true, so a tool without annotations is presented as the most
dangerous on the server. `test_surfaces` checks every listed tool, with resources on and off,
because the switch changes the list.

**PROT-22.** The hints are advisory: a client uses them to decide how to present a tool and whether
to ask its user. They are never a security boundary, and each is declared honestly.

**PROT-23.** A tool is read-only only when it changes nothing and hands the page no instruction. The
tools are `extract`, `outline`, `network_body`, `await_control` *(to be removed)*, kubed-mcp's `list_resources` and
`read_resource`, and `show`. `screenshot` and `print` are not, because each writes a file into the
workspace. A tool cannot be read-only only sometimes.

**PROT-24.** A tool is destructive wherever it hands the page an instruction the page is free to
interpret, because a click or a keypress can place an order and the server cannot tell which.
These are `interact`, `drag`, `press_key`, `dialog`, `execute_script` and `assert`. Four more are
destructive for what they do to the server's own state: `open_session`, `end_browser`, `keep_file`
and `delete_flow`. `run_flow` is destructive because its steps are.

**PROT-25.** A tool is idempotent when repeating the same call leaves the same state: `navigate`,
`frame`, `resize`, `save_site_data`, `save_flow`, `delete_flow`, `end_browser`, the read-only
tools above, and no other.

**PROT-26.** A tool is open-world when it reaches a browser or the Grid. Every tool is, except
kubed-mcp's two resource tools, which [quick-mcp DLV-6][delivery] annotates closed-world.

**PROT-27.** The exact hints of every tool are in
[tests/golden/tools-on.json](https://github.com/kubed-io/selenium-flow/blob/main/tests/golden/tools-on.json) and `tools-off.json`. A capability
row may also declare a visibility: `network_body` is visible to the model and to an app, so an MCP
App can call it.

## The instructions

**PROT-28.** The handshake result carries an `instructions` string, built in `mcp/instructions.py`.
The server builds it from a fixed text and up to two further paragraphs. The fixed text says:

- what the server is: a real Chrome or Firefox browser on a Selenium Grid that stays alive between
  calls;
- to name the workspace first, with `?workspace=<name>` or an `Sf-Workspace` header, and that no
  call takes a session id;
- the lifecycle: `open_session` first, then the other tools, then `end_browser`, including after a
  failure;
- that a selector is `{"xpath": ...}` or `{"css": ...}`, one and never both;
- that `url` is optional on most actions and navigates first when the browser is elsewhere;
- to prefer `extract` to read a page and use `execute_script` for what the tools do not cover.

**PROT-29.** A request resolved resources off (SURF-13) gets a paragraph saying that
everything the server has to read is a URI, how `read_resource(uri)` reads one and that
`list_resources` lists them. A last paragraph names the entry skill, worded by the request's Via:

- `mcp`: it points at `skill://selenium-flow/driving-a-browser/SKILL.md`, asks the client to read it
  before its first call ("with `read_resource`" when off), says that it ships with this server,
  and gives `skill://selenium-flow/<name>/SKILL.md` as where each of the server's skills reads,
  with a path a skill names read from that folder, with `FLOWS.md` in `building-flows` as the
  example. Under a gateway prefix the entry point, the pattern and the example all carry it
  (PLG-74);
- `extension`: it names the `driving-a-browser` skill as one the client already has from this
  server, and says that it describes this version;
- `local`: it names `selenium-flow:driving-a-browser`, installed with the server's plugin, and makes
  no claim about the version.

The last two name no URI (PLG-58, PLG-59).

**PROT-30.** `instructions.for_delivery`, registered with `mcp.instructions`
([quick-mcp DLV-11][delivery]), chooses the text for each `initialize` and `server/discover` from
the request's resolved `resources` and `via`, so the instructions and the listings agree. The server is built
with the text for on, which DLV-11 falls back to.

**PROT-31.** The skill's pointer is always given, since the plugin is always served (PLG-16). The
instructions do not mention the prompts, the agents or an extension, and they name the workspace
header only as `Sf-Workspace` (SURF-14).

## The MCP App

**PROT-32.** `show(uri)` draws one resource inside a client that can show UI (SURF-26 to
SURF-30). The client draws it from the shell resource `ui://selenium-flow/component`, a single HTML
page built from `ui/` that every view shares. The server sets no media type on that resource,
because FastMCP stamps `ui://` resources `text/html;profile=mcp-app` and a plain `text/html` is
ignored by the host.

**PROT-33.** `show` is listed only to a client that declares `io.modelcontextprotocol/ui`, as
SURF-15 says. The `ui://` resource is registered only when `mcp.apps` is on and the shell is
built.

**PROT-34.** The model reads a resource with `read_resource` to think. `show` is for when it
means a person to see the resource, so only `show` carries the app declaration.

**PROT-35.** An app's links are absolute and signed, because the host draws it on a sandbox origin
that is not this server. `server.public_base_url` makes them resolvable, and its origin is the one
the shell's policy allows for resources, connections and frames (SURF-26).

## What the server asks of a client

**PROT-36.** The server changes its answer for a client in five ways, and in each an unknown client
gets the assumption in the last column:

| It asks | The answer decides | Assumed when it cannot tell |
|---|---|---|
| Whether the model reads resources, as the request resolves resources (SURF-13) | kubed-mcp's two resource tools in the listing, and the instructions' paragraph | Yes |
| How the client gets the plugin's material, as the request resolves Via (SURF-13, SURF-16) | The instructions' last paragraph, and which of the plugin's entries the listings show | `mcp` |
| Whether the client declares `io.modelcontextprotocol/ui` | `show` in the listing | No |
| Whether the call asked to be a task | A task or the blocking call | The blocking call |
| Whether the call carries a `progressToken` | Progress notifications | None sent |

**PROT-37.** The server keeps no list of clients. kubed-mcp's ([quick-mcp DLV-15][delivery]) names
only clients known not to reach a resource. Every other client is assumed complete, and one that is
not says so with `Sf-Resources: off` (or `X-MCP-Resources: off`).

**PROT-38.** None of these checks fails a call. A check that cannot run leaves the client with the
data and costs it at most a plainer rendering.

**PROT-39.** The listing is filtered for each request and not at registration, so one server object
is right for every client at once. A tool left out of a listing stays callable.

## Failures at the protocol

**PROT-40.** A failed `tools/call` is a tool error result carrying one sentence, and a failed
`resources/read` is the MCP error of ERR-13. `skills/get` answers `-32602` for a URI it does not
serve (PLG-21), and `agents/get` for an unknown agent ([plugin.md](plugin.md)).

[delivery]: https://github.com/kubed-io/quick-mcp/wiki/delivery
[resources]: https://github.com/kubed-io/quick-mcp/wiki/resources

**PROT-42.** *(proposed)* No tool runs as an MCP task, and no task is registered for control: the
wait is a resource read with `?wait=` (LIVE-44), the same for every client. A client with the tasks
extension gets nothing more than one without (accepted, Dr K, 12-09). PROT-17 to PROT-20 describe a worker that runs a tool
as a task, and are reviewed with it.
