# Live control: a person's control as a workspace state, with `await_control`

**Status: DRAFT 2026-10-27 (Dr K, on #91).** Rulings marked *Dr K* are
settled. Rulings marked *agent's call* were told to Dr K on the issue, and he
reads them before approving; the pull request takes his corrections from the
thread. The requirements R1–R7 come from reading FastMCP 4.1.4, pydocket 0.27.0
and agentgateway v1.6.0 at their sources, and Dr K made them requirements
(15:54). One low item is open.

The spec builds on the live view (`2026-10-27-live-view-design.md`) and
replaces its ruling 35 where the two disagree: there, nothing was refused and
nothing paused. It also builds on the session monitor
(`2026-10-09-session-monitor-design.md`) and capture
(`2026-10-10-capture-design.md`).

## Brief

When a person takes Control of a workspace's browser in the live view, the
browser is theirs. The agent call already running finishes first. After it,
every caller on every surface is refused — MCP agents, HTTP callers, flows —
except reads that do not change the page. A refusal is a plain-text error,
which every client shows, and it names the way to wait: `await_control`. That
returns when the person hands back, with a summary of what happened, every page
they reached included, so the agent carries on rather than being blindsided.

`await_control` is the server's first long-running tool. A client with MCP
Tasks runs it in the background and is told when it ends; a client without
them gets a blocking call that streams progress and returns at a cap. The
long-running part is built so a second tool (`run_flow`, later) can reuse it.

**Why.** Seen live on the cluster on 10-27, testing #83 / #88:

1. Taking control locked nothing. A well-behaved agent that read "took
   control… check with them" stopped calling tools, and since the notices only
   ride on tool results, nothing ever told it the person had handed back.
2. The notice was invisible to Claude Code on every successful call. It is a
   text block, and Claude Code shows the model a tool's `structuredContent`
   (every selenium-flow tool has an output schema). With Dr K holding Control,
   an `execute_script` and an `extract` both came back as bare JSON; the
   hand-back line only arrived on a timed-out `interact`, an error.

## Rulings

1. **The agent's call finishes first** (Dr K, 10-27). Clicking Control while
   an agent call runs *requests* Control; the viewer says it is waiting for the
   agent's call. That call finishes normally, and its result carries the notice
   and the hint. Control is granted as soon as it ends; with no call running,
   at once.
2. **While a person has control, callers are refused** (Dr K), with an error
   in plain text: *"<who> has control of this browser since HH:MM UTC. Call
   `await_control`, which returns when they hand back."*
3. **Every surface is refused** (Dr K, 15:44). MCP agents, HTTP callers (n8n)
   and a running flow are refused at their next browser call, with the same
   message. A flow stops at its next step with the refusal. The person in
   control is never refused: their paste (`admin_live_paste` →
   `workspaces.paste`) and their VNC input go through.
4. **`await_control` is a capability** (Dr K, 15:44): a tool and an endpoint,
   one to one, a row in `CAPABILITIES`. The endpoint is a long poll.
5. **The hint is proactive, and the notice is structured** (Dr K). The result
   that ends the agent's in-flight call, and every refusal, tell it to call
   `await_control`. On MCP results the notice is also a `control` field in
   `structuredContent`, not only text.
6. **The hand-back summary** (Dr K): who had control and for how long, where
   the browser is now (URL and title), every page the person reached (ruling
   19), and an `outline` of the current page. Never pasted text, never
   keystrokes.
7. **The person's side** (Dr K). Handing back — Watch, closing the tab, or the
   grace running out — releases the waiting call. With several viewers, control
   is held while any of them is in Control.
8. **Tasks** (Dr K). `await_control` declares task support `optional`. The
   dependency is `fastmcp[tasks]`, with Docket's in-memory backend. A client on
   the older protocol gets the blocking path, with its cap.
9. **Docket stays in memory** (Dr K, 15:54). Control and the tunnels live only
   in the one selenium-flow process — the scaler goes 0↔1, never 2 — so a
   Redis-backed task gains nothing for `await_control`: after a restart it
   re-runs and returns at once. Whether Docket follows `workspace.store` is
   deferred to `run_flow`, with its costs written down (Out of scope).
10. **Reads answer while a person drives** (Dr K, 15:54). `extract`,
    `outline`, `screenshot`, `network_body` and resource reads answer while a
    person holds Control. A call whose `url` would navigate is refused like an
    acting call. `execute_script` counts as acting.
11. **What else answers, and what is refused** (*agent's call*). Also
    answering: `assert` and `print`, which change nothing on the page, and
    everything that never touches the browser — the flow library
    (`save_flow`, `delete_flow`, the listing), `keep_file`, resources. Refused:
    `navigate`, `interact`, `drag`, `write`, `press_key`, `execute_script`,
    `frame`, `resize`, `dialog`, `upload_file`, `save_site_data` (it opens a
    spare tab with an intercept), `open_session`, `end_browser`, and each
    browser-driving step of `run_flow`. The admin's End still works: it ends
    the session, `session.ended` closes the tunnels (4001) and releases
    control, and a waiting `await_control` returns saying the browser ended.
12. **The refusal is 409 Conflict** (*agent's call*), a new class in
    `errors.py` with its `responses` block in `spec/`. A 4xx because the
    request is well formed and the workspace's state forbids it now; a retry
    after the hand-back succeeds. The HTTP body is the usual error shape, and
    its message names `POST /browser/await-control`.
13. **"Requested" on the wire** (*agent's call*). While a call holds the
    session's lock, the proxy answers a Control ask with
    `{"type":"mode","mode":"requested"}`, which the gate treats as Watch. The
    page shows "waiting for the agent's call to finish", then `mode: "control"`
    once granted. Watch, or leaving, withdraws the request. Nothing in this
    issue forces the grant.
14. **The grant waits its turn on the session's lock** (*agent's call*). From
    the request on, the workspace counts as controlled for refusals, so a call
    already queued on the lock is refused when its turn comes (the check runs
    after the lock is taken). The grant takes its own turn on the lock —
    `workspace/locks.py` is fair, first come first served — so it lands right
    after the in-flight call; it releases at once and tells the tunnels on the
    loop. Reads keep answering throughout. `open_session` and `end_browser`
    take no lock and are checked directly.
15. **The blocking cap is 90 s** (*agent's call*), `live.await_cap`, no lower
    than two heartbeats. It is under Claude Code's two-minute move to the
    background, and the answer is SSE, which agentgateway's
    `backendRequestTimeout` does not bound. At the cap the call returns
    normally, not as an error: `handed_back: false` and *"still in <who>'s
    control; call again"*. The HTTP long poll has the same cap.
16. **`POST /browser/await-control`, no arguments** (*agent's call*), and the
    tool takes none. Annotations: `readOnlyHint: true`, `destructiveHint:
    false`.
17. **`await_control` with nobody in control returns at once** (*agent's
    call*). If a hand-back has not been said yet, it returns that hand-back's
    summary and counts as saying it, so the hand-back line is not repeated on
    the next result. Otherwise `control: null`, with the page.
18. **HTTP success results carry no notice** (*agent's call*). Ruling 35
    stands for successes: an HTTP caller reads fields, and learns of control
    from the 409.
19. **Every page the person reached, through BiDi** (Dr K, 15:59). Page loads
    are listened for only while a person holds Control, whether or not capture
    is on for the session, on capture's plumbing — the monitor's held
    connection — never a second connection. The summary lists each page in
    order, URL and title, each URL treated like any URL History keeps.
    *Agent's calls inside it:*
    - **The events:** `browsingContext.load` on top-level contexts, the page
      actually reached after redirects, and `browsingContext.historyUpdated`,
      a single-page app's route change. Not `navigationStarted`, which fires
      before redirects and for navigations that are then abandoned; not
      `fragmentNavigated`, which is the same page.
    - **The title:** BiDi events carry none, so one `script.evaluate` of
      `document.title` in that context, on the same connection, bounded by
      `REPLY_TIMEOUT`. A failure leaves the entry without a title.
    - **The URL, as History keeps it:** the last page keeps its whole URL;
      earlier ones keep origin and path (`urls.page_of`). A URL with no origin
      (`about:blank`, `data:`) records nothing.
    - **Bounded:** at most `HISTORY_CAP` (100) entries, the newest, and a
      `dropped` count when earlier ones went.
    - **BiDi unavailable** (`BidiUnavailable`): Control is still granted, and
      the summary says the pages could not be followed.
20. **The pages go into the summary and nowhere else** (Dr K, 15:59). Nothing
    is written to History. Recording a person's pages so that `save_site_data`
    can save an origin they signed in on by hand is its own change.

## Requirements

Dr K made these requirements (15:54). Each comes from the sources named in
Research.

- **R1. `Notices` guards a task's result.** For a call that becomes a task,
  middleware's `call_next` returns a `CreateTaskResult` (a pydantic
  `BaseModel`), not a `ToolResult`. `Notices` (`mcp/control.py`) appends to
  `result.content`, so it checks the type and passes a `CreateTaskResult`
  through untouched.
- **R2. The summary is built in `await_control`'s own body.** Docket runs the
  raw function, and `tasks/get` builds the result with
  `tool.convert_result(raw).to_mcp_result()`, with no middleware on the way.
  The summary and the `control` field are the function's return value.
- **R3. The workspace is captured at submission.** In the worker,
  `get_http_request()` raises, and `get_http_headers()` returns the snapshot
  taken at submission, which holds no URL: `?workspace=` is lost, and
  `clients.caller()` fails. The workspace is resolved in the request and
  carried into the worker — for instance middleware adding `x-workspace` to
  the request's scope before `call_next`, or a map filled at submission.
  Behind agentgateway only `X-Workspace` arrives anyway.
- **R4. A one-second poll interval:**
  `TaskConfig(mode="optional", poll_interval=timedelta(seconds=1))`. The
  default is 5 s, and the client polls; nothing is pushed.
- **R5. The blocking path streams.** Progress notifications on the existing
  heartbeat (`mcp/progress.py`, `HEARTBEAT`, 15 s), reused, not copied; the
  answer is SSE.
- **R6. One helper, for a second tool.** The wait-or-task part — the await,
  the heartbeat, the cap, the workspace captured at submission — is one helper
  a second `async` tool can wrap. A task tool must be `async`: `task=` on a
  sync function raises `ValueError` at decoration, and this repo's tools are
  sync.
- **R7. Control is a monitor reason, and capture never sees it.**
  `events_for["control"]` is ruling 19's events, with no collector. It is owed
  from the grant to the release (`attach` or `watch`, then
  `release(session_id, "control")`); with capture held, `_extend` subscribes
  the extra events on the same connection. Today one `Sink`
  (`capture.Capture`) hears every event and every `attached`, `replayed`,
  `detached` and `lost`. Control's events must reach control's own consumer,
  the episode's page list, and capture must not open a buffer, or count a
  hold, for a workspace that owes only control — or `Calls.wanted` turns true
  and changes how the lock is held and what hint a call carries. A sink per
  reason, or one that routes: the plan's choice. The deadline is kept by the
  person's presence (`monitor.touch`, live-view ruling 15); a connection held
  only for control closes clean at the release. Firefox fans events out to
  every socket, so a scoped listen filters locally. Nothing logs a page's URL
  or a Grid id.

## Research

**FastMCP 4.1.4 Tasks** (tag `v4.1.4`, the `fastmcp_tasks/` subtree; pydocket
0.27.0; read at the source on GitHub, not installed):

- `mcp.add_extension(TasksExtension(url=, name=, concurrency=,
  redelivery_timeout=, …))`; an argument left out falls back to the
  `FASTMCP_DOCKET_*` environment. `url` defaults to `memory://`, which is
  `burner_redis`, in process. A tool opts in with
  `@mcp.tool(task=TaskConfig(mode="optional"))`. The worker runs in the
  server's lifespan, and only when a task-enabled tool exists.
- The wire is SEP-2663, the extension `io.modelcontextprotocol/tasks`,
  negotiated only on `2026-07-28` (`MODERN_PROTOCOL_VERSIONS =
  ("2026-07-28",)`). The methods are `tasks/get`, `tasks/update` and
  `tasks/cancel`; `tasks/result`, `tasks/list` and the status notifications
  are gone. A client opts in per request, in
  `params._meta["io.modelcontextprotocol/clientCapabilities"].extensions`. A
  call that becomes a task answers `{"resultType":"task","taskId":…,
  "status":"working","ttlMs":900000,"pollIntervalMs":…}`. On a connection
  that began with `initialize`, an `optional` tool runs inline and `tasks/*`
  answer METHOD_NOT_FOUND.
- Middleware runs once, at submission, inside the request (R1, R2).
- In the worker, `ctx: Context` works (`is_background_task`, `task_id`);
  `ctx.report_progress` reaches the client only as its message, the
  `statusMessage` on `tasks/get`; the headers and the access token are
  restored, and there is no request (R3).
- `structuredContent` and `isError` survive `tasks/get`. A raised `ToolError`
  is a completed task with `isError`; only an `MCPError` makes it `failed`. A
  finished result can be read for 15 minutes (`execution_ttl`, fixed). Tasks
  are scoped by the token's `client_id` or `sub`. `tasks/cancel` cancels the
  wait. `memory://` is lost on a restart.

**agentgateway v1.6.0** (#2745, first shipped in v1.5.0):

- The same SEP-2663: it routes `tasks/get`, `tasks/update` and
  `tasks/cancel`; `tasks/list` and `tasks/result` get 404 / -32601 on a modern
  request, "unsupported method" on a legacy one.
- Task ids are namespaced `<target>+<id>` only when a route multiplexes
  targets; one target passes them through. FastMCP's ids hold no `+`.
- It speaks 2026-07-28 in full: `server/discover`, sessionless `_meta`, the
  `Mcp-Method` and `Mcp-Name` headers. It strips the tasks extension from a
  legacy client, which therefore gets the blocking path.
- `backendRequestTimeout` bounds a buffered plain-JSON MCP answer, not SSE;
  `responseIdleTimeout` and `sseKeepAlive` are off unless set.

**Clients** (Dr K, 15:33). Claude Code supports Tasks, on a 2026-07-28
connection. Without them it moves a slow call to the background after about
two minutes; progress resets its idle timer but not its per-server timeout.

**BiDi here.** Capture subscribes `browsingContext.contextCreated`,
`contextDestroyed`, `navigationStarted`, `navigationCommitted`,
`historyUpdated` and `fragmentNavigated` (`capture/__init__.py`, `EVENTS`) and
keeps the last 5 navigations. The monitor maps a reason to its events
(`server.py`: `Monitor(events_for={"capture": EVENTS}, collectors_for={"capture": COLLECTOR})`);
`_hold` opens, reads `getTree` for the top context, listens, subscribes and
adds the collectors, and `_extend` subscribes what a reason owed later adds.

## Design

A sketch; the plan settles the code.

### Control state (`live/tunnels.py`)

- Per workspace: requested → held → released. `Control(who, since, state)`;
  a released one carries `until` and the episode's pages, and at most one
  unsaid hand-back is kept per workspace (ruling 17).
- `Tunnel._control` asks through `_may_control`, the existing seam: with a
  call holding the session's lock the answer is `requested`, and the grant
  starts (ruling 14); otherwise `control`.
- The grant owes the monitor's `control` reason (R7); the release lets it go.
- `controlled(ws)` is true while requested or held, for refusals.
  `controlling(ws, who)` is true only while held, for paste.
- An `asyncio.Event` per episode is what `await_control` waits on; the
  session ending sets it too.

### The pages (rulings 19, 20; R7)

The episode's list is fed by the monitor's `control` events. On a top-level
`load` or `historyUpdated` it appends the URL, then reads the title. It is
shaped the way History shapes URLs when the summary is built, and it goes into
the summary and nowhere else.

### The refusal

- One check at the recipe hosts — `Calls.begin` or a sibling, as
  `Workspaces.act`, the bound write and a flow step reach it — after the lock
  is taken. `open_session` and `end_browser` are checked directly.
- The controller's paste is exempt through the tunnels and `who`, never for
  being an admin call.
- Which capabilities answer is a column of the table both surfaces are mounted
  from — `CAPABILITIES`, say `under_control: "answers" | "refused"` — pinned
  by a test.
- A read whose `url` the browser is not on is refused, by the same comparison
  the recipe uses to decide to navigate.
- The error class lives in `errors.py`, 409; on MCP it is a `ToolError`.
  `Notices` adds no takeover notice to it: it would say the same thing twice.

### The notice on MCP results (`mcp/control.py`)

- A `ToolResult` keeps the text block and gains
  `structured_content["control"] = {"who": [...], "since": "…Z", "state":
  "requested" | "held" | "handed_back", "hint": "…"}`.
- The output schemas must allow `control`: check whether FastMCP's derived
  schemas set `additionalProperties: false`, and whether any tool's output is
  wrapped (`{"result": …}`); declare it in the shared response shape if a
  client validates.
- A `CreateTaskResult` passes untouched (R1).
- The in-flight call's notice says the person asked for control and that it
  is theirs once this call ends, and to call `await_control`. The words are
  the plan's.

### `await_control`

- A `CAPABILITIES` row: route `await-control`, `POST`, no arguments,
  read-only annotations, and a `response` shape for the summary.
- One `async` body (R2, R6). Nobody in control: ruling 17. Otherwise it waits
  on the episode's event with the heartbeat, until `live.await_cap` on the
  blocking path, and builds the summary on the hand-back.
- The summary:

  ```json
  {"handed_back": true,
   "control": {"who": ["kelly"], "since": "…Z", "until": "…Z", "held_for": 312},
   "page": {"url": "…", "title": "…"},
   "visited": [{"url": "https://idp.example/login", "title": "Sign in"},
               {"url": "https://app.example/home?tab=2", "title": "Home"}],
   "dropped": 0,
   "outline": {}}
  ```

  `page` comes through `browser.page_state()`; `outline` is the `outline`
  action with its defaults. A browser that ended says so, with no page and no
  outline. Pages that could not be followed leave out `visited`, with a note.
- `routes.py` awaits the same function, with the same cap.

### Config

- `live.await_cap` (`LIVE_AWAIT_CAP`), default 90.
- No `FASTMCP_*` setting joins the schema. `TasksExtension` is given
  `url="memory://"` explicitly, so a stray `FASTMCP_DOCKET_URL` cannot move
  it.

### The UI (`ui/`)

The Live tab's toggle shows "waiting for the agent's call to finish" on
`requested`, then Control. `design/live.md` in project-docs gains the state if
it needs drawing.

### Docs

- SKILL.md gains a line in its routing table, and the control section goes in
  the reference that covers the lifecycle.
- The tool docstrings are prompt: what control means, and what a refusal
  looks like.
- The wiki page is generated; `docs/notes/await_control.notes.md` if prose is
  wanted.
- AGENTS.md replaces ruling 35's "nothing is refused" with a section on this.
- One CHANGELOG line.

## Out of scope

- Forcing the grant by cancelling the running call (`core/cancel.py`).
- Writing a person's pages into History, so `save_site_data` covers an origin
  they signed in on by hand (Dr K, 15:59).
- `run_flow` as a task, which needs its own ruling on replay.
- **Docket following `workspace.store`** (deferred, ruling 9). It can:
  `TasksExtension(url=, name=)` is set in code, from the `redis` section. What
  it costs:
  1. Docket's name is its key prefix. Under `REDIS_PREFIX` it needs a reserved
     sub-namespace that `RedisStore.records()` skips, as it skips
     `POINTER_NAMESPACE` (`workspace/store.py`, the SCAN). Otherwise `MGET`
     meets a stream, answers `WRONGTYPE`, and the admin list breaks.
  2. The task snapshot keeps every request header, `Authorization` included,
     in plaintext for about 30 minutes. `FASTMCP_TASKS_ENCRYPTION_KEY` covers
     only the snapshot — arguments and the cloudpickled result stay plain —
     and is set only from the environment, or by mutating
     `fastmcp_tasks.settings.tasks_settings` and calling `clear_codec_cache()`.
     The proposal was a key derived from `auth.token`.
  3. After a restart a task is reclaimed after `redelivery_timeout` (300 s)
     and run again from the start, never resumed. A live worker renews its
     lease every 75 s.
  4. Docket opens three Redis pools of its own and runs an idle worker loop,
     whose traffic is unmeasured.
- The control notice on HTTP successes (ruling 18).
- A cap on how long Control lasts, or on viewers (live-view ruling 14).

## Tests and checks

- **Unit:**
  - tunnels: request → grant → release; several viewers; leaving while
    requested; the grace; `session.ended`;
  - the grant waits for an in-flight call, and a queued call is refused;
  - refusals: MCP `ToolError`, HTTP 409 and its body, a flow step that stops
    the run; reads answer; a read with a navigating `url` is refused; the
    controller's paste goes through;
  - `Notices` passes a `CreateTaskResult` through and adds `control` to
    `structuredContent`;
  - `await_control` returns on the hand-back, on the browser ending, at the cap
    (`handed_back: false`), and at once with nobody in control;
  - the workspace reaches the worker from `?workspace=`;
  - the `control` reason subscribes with capture held and with capture off,
    and is released at the hand-back; capture's sink hears nothing of a
    control-only workspace, and `Calls.wanted` stays false;
  - pages in order, with titles, shaped like History, at most 100 with
    `dropped`; BiDi unavailable still grants Control.
- **Through a real FastMCP client that reads `structuredContent`:** with
  Tasks (`import fastmcp_tasks`, `Client(server, mode="auto")`,
  `call_tool_task`, `status()` working, the hand-back, `result()`); without
  (`mode="legacy"`, the blocking call, progress, the cap); and an acting call
  in flight carrying `control` in `structuredContent`.
- **Surfaces:** `tests/test_surfaces.py` gains `await_control` in its hand
  list, with its annotations pinned in both modes;
  `test_every_action_declares_a_response_shape`; the request schema is the
  tool schema; the 409 `responses` in `spec/`; `tests/test_boundaries.py`
  still holds for `live/` and `monitor/`.
- **Wiki:** regenerate; `tests/test_wiki.py`.
- **No new integration flow** (*agent's call*): a flow cannot take Control in
  the live view.
- **CI:** `ruff check .`, `pytest`, `npm --prefix ui ci && npm --prefix ui run
  build` and its `test`, `check` and `lint`, the CHANGELOG entry, and
  pip-audit over `fastmcp-tasks`, `pydocket` and `burner-redis`.
- **Live, on the cluster:** Claude Code through the gateway, with and without
  Tasks, against "Done when"; pages followed with capture on and off; and what
  is left of the live view's Task 12 Step 3: a shadow-DOM input keeping its
  caret, and 1012 when the server restarts with a viewer open. The paste
  checks were dropped: paste was seen working live (Dr K, 15:33).

## Done when

Dr K's, from the issue:

- An agent mid-call sees its call finish with the notice and the hint.
- Its next acting call is refused with the hint.
- `await_control` returns, with the summary, the moment the person hands back.
- All of it is visible in Claude Code on successful calls, tested through a
  real FastMCP client that reads `structuredContent`, with and without Tasks.

## Open

1. **(Low)** A second cancellation during `Tunnel.run`'s teardown skips
   `_close` (`live/tunnel.py`: `run`'s `finally` awaits `asyncio.wait(tasks)`,
   then `_close`). It can only happen at a forced shutdown. Fix it only if the
   fix stays simple, and never with anything that can hang a stop.

## Where the code is (read 2026-10-27)

- `mcp/control.py` — `Notices.on_call_tool`: a `TextContent` appended, or a
  sentence on a `ToolError`; the workspace read through `clients.caller()`.
- `live/tunnels.py` — `_moded` and `_release`, driven by `Tunnel.on_mode` and
  `on_end`; `controlled`, `controlling`, `notice`; `TAKEN`, `HANDED_BACK`;
  `_released`, popped once.
- `live/tunnel.py` — `_control` (presence and mode; Control needs `_piping`
  and `_may_control()`), `run`'s teardown, the close codes.
- `http/admin/live.py` — `admin_live_paste`: `tunnels.controlling(key, who)`,
  then `workspaces.paste` in the thread pool.
- `monitor/monitor.py` — the reasons (`events_for`, `collectors_for`);
  `attach`, `watch`, `release`, `touch`, `calling`, `called`; `_hold`,
  `_extend`, `_deliver` → `Sink.ingest`, one `Sink` today. `server.py` wires
  `events_for={"capture": …}`.
- `capture/__init__.py` — `EVENTS`; `capture/store.py` dispatches them.
- `workspace/locks.py` — `Turns`, `hold`, `driving`, `interrupt`: fair,
  reentrant, threads, keyed by Grid id.
- `workspace/calls.py` — `Calls.begin` and `end` at every recipe host;
  `wanted()` is true while capture holds a buffer.
- `workspace/store.py` — `touch`, `pruned` (only the top entry keeps its whole
  URL), `HISTORY_CAP = 100`; `RedisStore.records()` scans the prefix.
- `urls.py` — `page_of`, `origin_of`.
- `core/capabilities.py` — each row's `route` and `http_method`, under
  `/browser/`.
- `errors.py` — `status_for`: 404, 413, 400, 503, 500; no 409 yet.
- `mcp/progress.py` — `HEARTBEAT`, `Watch`, `_tick`, `reporting`.
- `pyproject.toml` — `fastmcp>=4.0.0,<5`, `mcp>=2.0,<3`. `fastmcp[tasks]`
  4.1.4 pins `fastmcp-tasks` 4.1.4, which needs `pydocket>=0.26.1`.
