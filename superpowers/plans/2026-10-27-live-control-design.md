# Live control: a person's control as a workspace state, with `await_control`

> **Overtaken 12-09.** `await_control` is removed: a refusal registers a `task://` wait that ends
> with the hand-back summary, and control is read at `workspace://current/control`. Rulings 4, 6 to
> 9, 15 to 17, 29 and 30 are overtaken; see
> [control without await_control](2026-12-09-control-without-await-design.md).
>
> **History.** Shipped in #93, from issue #91. What it asked for now lives in the living spec:
> [live-view-and-control](../specs/live-view-and-control.md) (LIVE-15 to LIVE-35). The rulings hold
> as follows: the request, the grant and the hand-back in rulings 1, 7, 13, 14, 23 and 25
> (LIVE-16 to LIVE-20); every surface refused, `Controlled` as a 409, one sentence, flows stopped
> in rulings 2, 3, 12, 24 and 32 (LIVE-21 to LIVE-24); what answers under control in rulings 10,
> 11, 21 and 22 (LIVE-22, LIVE-23); the structured notice and its once-only hand-back in rulings 5
> and 18 (LIVE-25 to LIVE-27); `await_control` in rulings 4, 6, 8, 9, 15 to 17, 29 and 30 and R1
> to R5 (LIVE-28 to LIVE-34); the person's pages in rulings 19, 20, 26 to 28 and R7 (LIVE-33,
> LIVE-35). R6 (one helper for the next waiting tool) is `mcp/waiting.py`, and rulings 31 and 33
> are code layout.
> **Overtaken:**
> - Ruling 1 grants control at once when no call is running. The viewer is told `requested` first
>   even then, because the grant waits for the pages to be followed (LIVE-17).
> - Ruling 31 names the private header `x-selenium-flow-workspace`. It is `sf-carried-workspace`.
> - The docs, SKILL.md, AGENTS.md and CHANGELOG items and the Live tab's wording are not
>   requirements; the tab is in [admin-ui](../specs/admin-ui.md).

**Status: DRAFT 2026-10-27 (Dr K, on #91; finished on #93).** Rulings marked
*Dr K* are settled. Rulings marked *agent's call* were put to Dr K on the issue
or on #93, and he reads them before approving. The requirements R1–R7 come from
reading FastMCP 4.1.4, pydocket 0.27.0 and agentgateway v1.6.0 at their
sources, and Dr K made them requirements (15:54).

Round 1 on #93 checked the draft against the code at the head of `issue-91`
and changed it in these places:

- ruling 11: `assert` is refused, not answered (ruling 21);
- ruling 14: the grant's turn is a mark in the lock's queue, not a thread
  (ruling 25);
- ruling 2 and ruling 12: one refusal sentence for both surfaces (ruling 24);
- rulings 21–33 are new.

PyPI confirms `fastmcp` 4.1.4 is the newest release and that its `tasks` extra
pins `fastmcp-tasks==4.1.4`. The rest of the FastMCP facts are still as read at
the source. The plan's first task pins them as tests against what installs.
Nothing is open.

The spec builds on the live view (`2026-10-27-live-view-design.md`) and
replaces its ruling 35 where the two disagree: there, nothing was refused and
nothing paused. It also builds on the session monitor
(`2026-10-09-session-monitor-design.md`) and capture
(`2026-10-10-capture-design.md`).

## Brief

When a person takes Control of a workspace's browser in the live view, the
browser is theirs. The agent call already running finishes first. After it,
every caller on every surface is refused (MCP agents, HTTP callers, flows),
except reads that change nothing the person sees. A refusal is a plain-text
error, which every client shows, and it names the way to wait:
`await_control`. That returns when the person hands back, with a summary of
what happened, every page they reached included, so the agent carries on
rather than being blindsided.

`await_control` is the server's first long-running tool. A client with MCP
Tasks runs it in the background and is told when it ends. A client without
them gets a blocking call that streams progress and returns at a cap. The
long-running part is built so a second tool (`run_flow`, later) can reuse it.

**Why.** Seen live on the cluster on 10-27, testing #83 / #88:

1. Taking control locked nothing. A well-behaved agent that read "took
   control… check with them" stopped calling tools. The notices only ride on
   tool results, so nothing ever told it the person had handed back.
2. The notice was invisible to Claude Code on every successful call. It is a
   text block, and Claude Code shows the model a tool's `structuredContent`
   (every selenium-flow tool has an output schema). With Dr K holding Control,
   an `execute_script` and an `extract` both came back as bare JSON. The
   hand-back line only arrived on a timed-out `interact`, which is an error.

## Rulings

1. **The agent's call finishes first** (Dr K, 10-27). Clicking Control while
   an agent call runs *requests* Control, and the viewer says it is waiting for
   the agent's call. That call finishes normally, and its result carries the
   notice and the hint. Control is granted as soon as it ends. With no call
   running, it is granted at once.
2. **While a person has control, callers are refused** (Dr K), with an error
   in plain text. Ruling 24 fixes the words.
3. **Every surface is refused** (Dr K, 15:44). MCP agents, HTTP callers (n8n)
   and a running flow are refused at their next browser call, with the same
   message. A flow stops at its next step with the refusal, whatever that
   step's `onError` says. The person in control is never refused: their paste
   (`admin_live_paste` → `workspaces.paste`) and their VNC input go through.
4. **`await_control` is a capability** (Dr K, 15:44): a tool and an endpoint,
   one to one, a row in `CAPABILITIES`. The endpoint is a long poll.
5. **The hint is proactive, and the notice is structured** (Dr K). The result
   that ends the agent's in-flight call, and every refusal, tell the agent to
   call `await_control`. On MCP results the notice is also a `control` field in
   `structuredContent`, not only text.
6. **The hand-back summary** (Dr K) says:
   - who had control and for how long;
   - where the browser is now (URL and title);
   - every page the person reached (ruling 19);
   - an `outline` of the current page.

   It never holds pasted text or keystrokes.
7. **The person's side** (Dr K). Handing back releases the waiting call. A
   person hands back by switching to Watch, by closing the tab, or by letting
   the grace run out. With several viewers, control is held while any of them
   is in Control.
8. **Tasks** (Dr K). `await_control` declares task support `optional`. The
   dependency is `fastmcp[tasks]`, with Docket's in-memory backend. A client on
   the older protocol gets the blocking path, with its cap.
9. **Docket stays in memory** (Dr K, 15:54). Control and the tunnels live only
   in the one selenium-flow process (the scaler goes 0↔1, never 2), so a
   Redis-backed task gains nothing for `await_control`: after a restart it
   re-runs and returns at once. Whether Docket follows `workspace.store` is
   deferred to `run_flow`, with its costs written down (Out of scope).
10. **Reads answer while a person drives** (Dr K, 15:54). `extract`,
    `outline`, `screenshot`, `network_body` and resource reads answer while a
    person holds Control. A call whose `url` would navigate is refused like an
    acting call. `execute_script` counts as acting.
11. **What else answers, and what is refused** (*agent's call*, corrected by
    ruling 21).
    - Also answering: `print`, which changes nothing on the page, and
      everything that never touches the browser. That is the flow library
      (`save_flow`, `delete_flow`, the listing), `keep_file` and resources.
    - Refused: `navigate`, `interact`, `drag`, `write`, `press_key`,
      `execute_script`, `assert`, `frame`, `resize`, `dialog`, `upload_file`,
      `save_site_data` (it opens a spare tab with an intercept),
      `open_session`, `end_browser`, and each browser-driving step of
      `run_flow`.
    - The admin's End still works. It ends the session, `session.ended` closes
      the tunnels (4001) and releases control, and a waiting `await_control`
      returns saying the browser ended.
12. **The refusal is 409 Conflict** (*agent's call*). It is a new class,
    `faults.Controlled`, given 409 in `errors.py`, with its `responses` entry
    in `spec/`. A 4xx, because the request is well formed and the workspace's
    state forbids it now; a retry after the hand-back succeeds. The HTTP body
    is the usual error shape.
13. **"Requested" on the wire** (*agent's call*). While a call holds or awaits
    its turn on the session's lock, the proxy answers a Control ask with
    `{"type":"mode","mode":"requested"}`, which the gate treats as Watch.
    - The page shows "waiting for the agent's call to finish", then
      `mode: "control"` once Control is granted.
    - Watch, or leaving, withdraws the request.
    - Nothing in this issue forces the grant.
14. **The grant waits its turn on the session's lock** (*agent's call*; ruling
    25 settles the mechanism).
    - From the request on, the workspace counts as controlled for refusals.
      The check runs after a call has its turn, so a call already queued on
      the lock is refused when its turn comes.
    - The grant waits only for the calls that asked before it, so it lands
      right after the in-flight call.
    - Reads keep answering throughout.
    - `open_session` and `end_browser` take no lock, and are checked directly.
15. **The blocking cap is 90 s** (*agent's call*), `live.await_cap`, no lower
    than 30 s (two of `mcp/progress.py`'s 15 s heartbeats).
    - It is under Claude Code's two-minute move to the background. The answer
      is SSE, which agentgateway's `backendRequestTimeout` does not bound.
    - At the cap the call returns normally, not as an error, with
      `handed_back: false` and *"still in <who>'s control; call again"*.
    - The HTTP long poll has the same cap.
16. **`POST /browser/await-control`, no arguments** (*agent's call*), and the
    tool takes none. Annotations: `readOnlyHint: true`, `destructiveHint:
    false`.
17. **`await_control` with nobody in control returns at once** (*agent's
    call*). If a hand-back has not been said yet, it returns that hand-back's
    summary, and that counts as saying it, so the hand-back line is not
    repeated on the next result. Otherwise it returns `control: null`, with the
    page.
18. **HTTP success results carry no notice** (*agent's call*). Live-view
    ruling 35 stands for successes: an HTTP caller reads fields, and learns of
    control from the 409.
19. **Every page the person reached, through BiDi** (Dr K, 15:59). Page loads
    are listened for only while a person holds Control, whether or not capture
    is on for the session. They are heard on capture's plumbing, the monitor's
    held connection, never a second connection. The summary lists each page
    in order, URL and title, each URL treated like any URL History keeps.
    *Agent's calls inside it:*
    - **The events:** `browsingContext.load` (the page actually reached,
      after redirects) and `browsingContext.historyUpdated` (a single-page
      app's route change), on top-level contexts (ruling 26). Not
      `navigationStarted`, which fires before redirects and for navigations
      that are then abandoned. Not `fragmentNavigated`, which is the same
      page.
    - **The title:** BiDi events carry none. So one `script.evaluate` of
      `document.title` runs in that context, on the same connection, bounded
      by `REPLY_TIMEOUT`. A failure leaves the entry without a title.
    - **The URL, as History keeps it:** the last page keeps its whole URL,
      credentials cut (`urls.without_userinfo`). Earlier ones keep origin and
      path (`urls.page_of`). A URL with no origin (`about:blank`, `data:`)
      records nothing.
    - **Bounded:** at most `HISTORY_CAP` (100) entries, the newest, and a
      `dropped` count when earlier ones went.
    - **BiDi unavailable** (`BidiUnavailable`): Control is still granted, and
      the summary says the pages could not be followed.
20. **The pages go into the summary and nowhere else** (Dr K, 15:59). Nothing
    is written to History. Recording a person's pages so that `save_site_data`
    can save an origin they signed in on by hand is its own change.

*Round 1 on #93, from checking the draft against the code. All are agent's
calls.*

21. **`assert` is refused.** The draft let it answer as a read. But it runs
    the caller's JavaScript exactly as `execute_script` does
    (`Actions.assert_`), and its row is annotated destructive. A 900 s
    `assert` would also hold the session's lock against the person's paste.
22. **A `screenshot` that would resize the window is refused**, like a
    navigating `url`: `width`, `height` or `full_page`. A plain screenshot
    answers. `width` and `height` leave the person's window at the new size,
    and `full_page` resizes it under them for the capture.
23. **A withdrawn request ends an episode like a release.** The in-flight
    call was already told that control was asked for, so the agent waits.
    Watch or leaving before the grant ends the episode, releases
    `await_control`, and the summary says `held_for: 0`.
24. **One refusal sentence, for both surfaces:** *"<who> has control of this
    browser since HH:MM UTC. Call await_control (POST /browser/await-control),
    which returns when they hand back."*
    - While Control is only requested, it reads *"<who> asked for control of
      this browser at HH:MM UTC. …"*, and ends the same way.
    - `<who>` is said as today's notice says it: `admin` and `open` become
      "a person", and two names are joined with "and".
    - A flow's failed step carries the same sentence.
25. **The grant's turn is a mark in the lock's queue.** `Turns.mark()` takes a
    ticket and abandons it at once, so no call ever waits on it. The grant
    then looks every 0.1 s, from the loop, for the queue to pass that ticket.
    A thread blocked on the lock would have been simpler, but it would sit in
    the default executor behind a 900 s `assert`, and the loop's shutdown
    joins that executor: a stop would hang.
26. **Top-level contexts only.** A page counts when its context is the top
    context the hold learned, or one created with no parent
    (`browsingContext.contextCreated`). A frame's load is not a page. A tab
    that was already open before the hold, other than the top, is not
    followed.
27. **The grant waits for the pages to be followed**, up to
    `ATTACH_TIMEOUT` (15 s), so no page the person reaches is missed. With a
    connection already held for capture, this is one `session.subscribe`.
    Should following fail, the grant goes ahead (ruling 19's last bullet).
28. **`Monitor.capturing` means capture's connection.** A connection held
    only for control is not capture. Otherwise `workspace://current` would
    report `capturing: true` for a workspace that never asked for it.
29. **`await_control` records nothing in History.** Its own read settles with
    the URL withheld, so the TTL slides and nothing else is written. The
    agent's next call records the page as any call does.
30. **`await_control` is not a flow step**, listed in `flowdoc.NOT_STEPS`. A
    flow cannot wait for a person; it stops at the refusal. Its row is marked
    `waits=True`, the row both surfaces serve with their own body (like
    `open_session`), and the column the next long-running tool sets too.
31. **The workspace reaches the task's worker in a private header**,
    `x-selenium-flow-workspace`. It is set at submission from the caller's
    name, and read only where there is no request, in a background task. A
    client sending it on an ordinary request is ignored, and at submission it
    is overwritten.
32. **A refused call is not begun.** The check runs before `Calls` tells the
    monitor a call is under way. So a refusal leaves no in-flight count behind
    and publishes no `call.finished`.
33. **Every call takes its turn at the host.** `Workspaces._said` holds the
    session's lock for every call, not only with capture on, so the refusal
    is checked after the turn (ruling 14). The lock is reentrant, and
    `Recipe.run` inside takes it again for free.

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
- **R3. The workspace is captured at submission** (ruling 31).
  - In the worker, `get_http_request()` raises.
  - `get_http_headers()` returns the snapshot taken at submission, which holds
    no URL, so `?workspace=` is lost and `clients.caller()` cannot name the
    workspace.
  - Behind agentgateway only `X-Workspace` arrives anyway.
- **R4. A one-second poll interval:**
  `TaskConfig(mode="optional", poll_interval=timedelta(seconds=1))`. The
  default is 5 s, and the client polls; nothing is pushed.
- **R5. The blocking path streams.** Progress notifications go out on the
  existing heartbeat (`mcp/progress.py`, `HEARTBEAT`, 15 s), reused, not
  copied. The answer is SSE.
- **R6. One helper, for a second tool.** The wait-or-task part is one helper
  that a second `async` tool can wrap. It covers the await, the heartbeat, the
  cap and the workspace captured at submission. A task tool must be `async`:
  `task=` on a sync function raises `ValueError` at decoration, and this
  repo's tools are sync.
- **R7. Control is a monitor reason, and capture never sees it.**
  - `events_for["control"]` holds ruling 19's events and
    `contextCreated`, with no collector.
  - It is owed from the grant to the release (`attach`, then
    `release(session_id, "control")`). With capture held, `_extend`
    subscribes the extra events on the same connection.
  - Today one `Sink` (`capture.Capture`) hears every event and every
    `attached`, `replayed`, `detached` and `lost`. Control's events must reach
    control's own consumer, the episode's page list.
  - Capture must not open a buffer, or count a hold, for a workspace that owes
    only control. Otherwise `Calls.wanted` turns true and changes how the
    lock is held and what hint a call carries. The plan's choice: a sink per
    reason.
  - The person's presence keeps the deadline (`monitor.touch`, live-view
    ruling 15). A connection held only for control closes clean at the
    release.
  - Firefox fans events out to every socket, so a scoped listen filters
    locally.
  - Nothing logs a page's URL or a Grid id.

## Research

**FastMCP 4.1.4 Tasks.** Read at the source on GitHub: tag `v4.1.4`, the
`fastmcp_tasks/` subtree, and pydocket 0.27.0. On PyPI, `fastmcp[tasks]`
4.1.4 requires `fastmcp-tasks==4.1.4`.

- **Setup.** `mcp.add_extension(TasksExtension(url=, name=, concurrency=,
  redelivery_timeout=, …))`. An argument left out falls back to the
  `FASTMCP_DOCKET_*` environment. `url` defaults to `memory://`, which is
  `burner_redis`, in process. A tool opts in with
  `@mcp.tool(task=TaskConfig(mode="optional"))`. The worker runs in the
  server's lifespan, and only when a task-enabled tool exists.
- **The wire** is SEP-2663, the extension `io.modelcontextprotocol/tasks`.
  - It is negotiated only on `2026-07-28` (`MODERN_PROTOCOL_VERSIONS =
    ("2026-07-28",)`).
  - The methods are `tasks/get`, `tasks/update` and `tasks/cancel`.
    `tasks/result`, `tasks/list` and the status notifications are gone.
  - A client opts in per request, in
    `params._meta["io.modelcontextprotocol/clientCapabilities"].extensions`.
  - A call that becomes a task answers `{"resultType":"task","taskId":…,
    "status":"working","ttlMs":900000,"pollIntervalMs":…}`.
  - On a connection that began with `initialize`, an `optional` tool runs
    inline and `tasks/*` answer METHOD_NOT_FOUND.
- **Middleware** runs once, at submission, inside the request (R1, R2).
- **In the worker**, `ctx: Context` works (`is_background_task`, `task_id`).
  `ctx.report_progress` reaches the client only as its message, the
  `statusMessage` on `tasks/get`. The headers and the access token are
  restored, and there is no request (R3).
- **Results.** `structuredContent` and `isError` survive `tasks/get`. A raised
  `ToolError` is a completed task with `isError`; only an `MCPError` makes it
  `failed`. A finished result can be read for 15 minutes (`execution_ttl`,
  fixed). Tasks are scoped by the token's `client_id` or `sub`.
  `tasks/cancel` cancels the wait. `memory://` is lost on a restart.

**agentgateway v1.6.0** (#2745, first shipped in v1.5.0):

- It speaks the same SEP-2663. It routes `tasks/get`, `tasks/update` and
  `tasks/cancel`. `tasks/list` and `tasks/result` get 404 / -32601 on a modern
  request, and "unsupported method" on a legacy one.
- Task ids are namespaced `<target>+<id>` only when a route multiplexes
  targets; one target passes them through. FastMCP's ids hold no `+`.
- It speaks 2026-07-28 in full: `server/discover`, sessionless `_meta`, and
  the `Mcp-Method` and `Mcp-Name` headers. It strips the tasks extension from
  a legacy client, which therefore gets the blocking path.
- `backendRequestTimeout` bounds a buffered plain-JSON MCP answer, not SSE.
  `responseIdleTimeout` and `sseKeepAlive` are off unless set.

**Clients** (Dr K, 15:33). Claude Code supports Tasks, on a 2026-07-28
connection. Without them it moves a slow call to the background after about
two minutes. Progress resets its idle timer, but not its per-server timeout.

**BiDi here.**

- Capture subscribes `browsingContext.contextCreated`, `contextDestroyed`,
  `navigationStarted`, `navigationCommitted`, `historyUpdated` and
  `fragmentNavigated` (`capture/__init__.py`, `EVENTS`), and keeps the last 5
  navigations.
- The monitor maps a reason to its events (`server.py`:
  `Monitor(events_for={"capture": EVENTS}, collectors_for={"capture":
  COLLECTOR}, sink=capture)`).
- `_hold` opens, reads `getTree` for the top context, tells the sink
  `attached`, listens, subscribes and adds the collectors. `_extend`
  subscribes what a reason owed later adds. Both tell the one sink
  everything.

## Design

The plan settles the code; this is the shape.

### Control state (`live/control.py`)

- **An episode per workspace:** requested → held → released.
  - It records who asked, in order; the Grid id; when it was requested,
    granted and released; its page list; and an `asyncio.Event` set at its
    end.
  - At most one unsaid hand-back is kept per workspace (ruling 17).
- **Asking.** `Tunnel` asks through `Controls` rather than `_may_control`. The
  episode starts requested and the gate shuts at once. When the lock's queue
  has already passed the request's mark, Control is granted at once. Otherwise
  the viewer hears `requested`, and the grant lands when the queue passes the
  mark (ruling 25).
- **The grant** owes the monitor's `control` reason (R7, ruling 27), then
  tells every requesting tunnel `control`.
- **The release** is the last holder or requester leaving. It lets the reason
  go, records the hand-back and sets the event.
- **The gate** is a dict from Grid id to a frozen snapshot, replaced whole and
  read from worker threads. `refusal(session_id, tool)` reads it.
  `controlling(workspace, who)` is true only while held, for paste.

### The pages (rulings 19, 20, 26; R7)

`live/pages.py` is the `control` reason's sink. It keeps a list per Grid id
while an episode follows it. On a top-level `load` or `historyUpdated` it
appends the URL, then reads the title. The list is shaped the way History
shapes URLs when the summary is built, and goes into the summary and nowhere
else.

### The refusal

- **At the hosts.** `Calls.begin(..., tool=)` checks first, after the host
  has its turn (rulings 32, 33). `Workspaces.act`, `paste`, the bound write
  and a flow step all reach it.
- **The navigation check.** `Actions._at` checks before `ensure_url` would
  navigate. So does `screenshot` before it resizes (ruling 22).
- **Lifecycle calls.** `open_session` and `end_browser` are checked directly.
- **Paste.** The controller's paste is exempt by its tool name, `paste`, which
  only the admin paste route can send, after its own `controlling` check.
- **The column.** Which capabilities answer is a column of `CAPABILITIES`,
  `under_control: "answers" | "refused"`, defaulting to refused and pinned by
  a test.
- **The error.** `faults.Controlled` is a 409, and on MCP a `ToolError`.
  `Notices` adds no takeover notice to it.
- **Flows.** A flow step refused stops the run whatever its `onError` says.

### The notice on MCP results (`mcp/control.py`)

- A `ToolResult` keeps the text block and gains
  `structured_content["control"] = {"state": "requested" | "held" |
  "handed_back", "who": […], "since": "…Z", "hint": "…"}`. A result with no
  structured content gets one holding only `control`.
- A `CreateTaskResult` passes untouched (R1).
- The output schemas are FastMCP's from `-> dict`, open to extra keys. The
  plan pins that a client's validation accepts `control`.

### `await_control`

- **The row.** A `CAPABILITIES` row with route `await-control`, `POST`, no
  arguments, read-only annotations, `under_control: "answers"`, `waits=True`,
  and a `response` shape for the summary.
- **The wait.** One async body serves both surfaces (R2, R6). With nobody in
  control it answers at once (ruling 17). Otherwise it waits on the episode's
  event, until `live.await_cap` on the blocking paths, then builds the summary
  through `Workspaces.handed_back`. That reads the page and the outline
  without reopening a browser, and settles with the URL withheld.
- **The summary:**

  ```json
  {"handed_back": true,
   "ended": false,
   "control": {"who": ["alex"], "since": "…Z", "until": "…Z", "held_for": 312},
   "page": {"url": "…", "title": "…"},
   "visited": [{"url": "https://idp.example/login", "title": "Sign in"},
               {"url": "https://app.example/home?tab=2", "title": "Home"}],
   "dropped": 0,
   "outline": {"count": 0, "total": 0, "elements": []},
   "message": "alex handed back at 15:17 UTC after 5m12s; …"}
  ```

  - A browser that ended says so, with `ended: true` and no page or outline.
  - Pages that could not be followed leave out `visited`, and the message says
    why.
- **The MCP tool** wraps the body in the R6 helper: progress on the heartbeat,
  and the cap off when `ctx.is_background_task`.
- **The route** awaits the same body with the cap, on the loop, holding no
  worker thread while it waits.

### Config

- `live.await_cap` (`LIVE_AWAIT_CAP`), default 90, `ge=30`.
- No `FASTMCP_*` setting joins the schema. `TasksExtension` is given
  `url="memory://"` explicitly, so a stray `FASTMCP_DOCKET_URL` cannot move
  it.

### The UI (`ui/`)

The Live tab's toggle shows "waiting for the agent's call to finish" on
`requested`, then Control. `design/live.md` in project-docs gains the state if
it needs drawing.

### Docs

- SKILL.md gains a line in its routing table. The control section goes in
  `references/WORKSPACES.md`, which covers the lifecycle.
- The tool docstrings are prompt: what control means, and what a refusal
  looks like.
- The wiki page is generated. Prose a schema cannot carry goes in
  `docs/notes/await_control.notes.md`.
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
     in plaintext for about 30 minutes.
     - `FASTMCP_TASKS_ENCRYPTION_KEY` covers only the snapshot. Arguments and
       the cloudpickled result stay plain.
     - The key is set only from the environment, or by mutating
       `fastmcp_tasks.settings.tasks_settings` and calling
       `clear_codec_cache()`.
     - The proposal was a key derived from `auth.token`.
  3. After a restart, a task is reclaimed after `redelivery_timeout` (300 s)
     and run again from the start, never resumed. A live worker renews its
     lease every 75 s.
  4. Docket opens three Redis pools of its own and runs an idle worker loop,
     whose traffic is unmeasured.
- The control notice on HTTP successes (ruling 18).
- A cap on how long Control lasts, or on viewers (live-view ruling 14).

## Tests and checks

- **Unit:**
  - tunnels and episodes: request → grant → release; several viewers; leaving
    while requested (ruling 23); the grace; `session.ended`; the server
    stopping with a grant pending;
  - the grant waits for an in-flight call, and a queued call is refused;
  - refusals: an MCP `ToolError`, the HTTP 409 and its body, and a flow step
    that stops the run despite `onError: continue`. Reads answer; a read with
    a navigating `url` is refused; a resizing screenshot is refused; the
    controller's paste goes through;
  - `Notices` passes a `CreateTaskResult` through and adds `control` to
    `structuredContent`;
  - `await_control` returns on the hand-back, on the browser ending, at the cap
    (`handed_back: false`), and at once with nobody in control;
  - the workspace reaches the worker from `?workspace=`;
  - the `control` reason subscribes with capture held and with capture off, and
    is released at the hand-back. Capture's sink hears nothing of a
    control-only workspace, `Calls.wanted` stays false, and `capturing` stays
    false;
  - pages come in order, with titles, shaped like History, at most 100 with
    `dropped`. A frame's load is not a page. BiDi unavailable still grants
    Control.
- **Through a real FastMCP client that reads `structuredContent`:**
  - with Tasks: `import fastmcp_tasks`, `Client(server, mode="auto")`,
    `call_tool_task`, `status()` working, the hand-back, `result()`;
  - without them: `mode="legacy"`, the blocking call, progress, the cap;
  - an acting call in flight carrying `control` in `structuredContent`.
- **Surfaces:**
  - `tests/test_surfaces.py` gains `await_control` in its hand list, with its
    annotations pinned in both modes;
  - `test_every_action_declares_a_response_shape`;
  - the request schema is the tool schema;
  - the 409 `responses` in `spec/`;
  - `tests/test_boundaries.py` still holds for `live/` and `monitor/`.
- **Wiki:** regenerate; `tests/test_wiki.py`.
- **No new integration flow** (*agent's call*): a flow cannot take Control in
  the live view.
- **CI:**
  - `ruff check .` and `pytest`;
  - `npm --prefix ui ci && npm --prefix ui run build`, and its `test`, `check`
    and `lint`;
  - the CHANGELOG entry;
  - pip-audit over `fastmcp-tasks`, `pydocket` and `burner-redis`.
- **Live, on the cluster:**
  - Claude Code through the gateway, with and without Tasks, against "Done
    when";
  - pages followed with capture on and with capture off;
  - what is left of the live view's Task 12 Step 3: a shadow-DOM input keeping
    its caret, and 1012 when the server restarts with a viewer open.

  The paste checks were dropped: paste was seen working live (Dr K, 15:33).

## Done when

Dr K's, from the issue:

- An agent mid-call sees its call finish with the notice and the hint.
- Its next acting call is refused with the hint.
- `await_control` returns, with the summary, the moment the person hands back.
- All of it is visible in Claude Code on successful calls, tested through a
  real FastMCP client that reads `structuredContent`, with and without Tasks.

## Open

Nothing. The low item, a second cancellation during `Tunnel.run`'s teardown
skipping `_close`, has a fix that stays simple, and the plan takes it:
`_close` runs in a `finally` around the wait for the tasks. Its own awaits are
bounded already (`CLOSE_TIMEOUT`), so it cannot hang a stop.

## Where the code is (read 2026-10-27, head of `issue-91`)

- `mcp/control.py`: `Notices.on_call_tool` appends a `TextContent`, or adds a
  sentence to a `ToolError`. It reads the workspace through
  `clients.caller()`. `failures.Explained` raises its `ToolError` `from` the
  original exception.
- `live/tunnels.py`: `_moded` and `_release`, driven by `Tunnel.on_mode` and
  `on_end`; `controlled`, `controlling`, `notice`; `TAKEN`, `HANDED_BACK`;
  `_released`, popped once.
- `live/tunnel.py`: `_control` (Control needs `_piping` and `_may_control()`,
  which the route never sets); `run`'s teardown; the close codes.
  `live/rfb.Mode` is `watch | control`, and the gate reads it.
- `http/admin/live.py`: `admin_live_paste` checks
  `tunnels.controlling(key, who)`, then runs `workspaces.paste` in the thread
  pool.
- `monitor/monitor.py`:
  - the reasons (`events_for`, `collectors_for`); `attach` (from a worker
    thread only), `watch`, `release`, `touch`, `calling`, `called`;
  - `_hold`, `_extend`, `_deliver` → `Sink.ingest`; one `Sink` today;
  - `capturing()` is true for any held connection.
- `capture/__init__.py`: `EVENTS`. `capture/store.py` dispatches them.
- `workspace/locks.py`: `Turns` (tickets, `_abandoned`), `hold`, `driving`,
  `interrupt`. Fair, reentrant, threads, keyed by Grid id, weak.
- `workspace/calls.py`: `Calls.begin` and `end` at every recipe host.
  `wanted()` is true while capture holds a buffer.
- `workspace/workspaces.py`: `_said` takes the lock only when
  `calls.wanted(name)`. `act`, `paste`, `browser()` (no reopen), `settle`.
- `secrets.perform_write`: `locks.driving` around `calls.begin`, the page read
  and the write.
- `flows/api.run_for`: `step_started` calls `calls.begin`.
  `flows/engine._take` holds `locks.driving` per step. In `_drive`, a failed
  step goes on when `onError == "continue"` and it is neither an assertion nor
  `Cancelled`.
- `flows/document.NOT_STEPS`; `flows/api.RUNNABLE`.
- `core/actions.py`: `_at` → `browser.ensure_url` (`normalize_url` compare,
  then `go`). `screenshot` resizes for `width` / `height` and around
  `full_page`. `assert_` evaluates the caller's script. `network_body` takes
  no lock.
- `core/capabilities.py`: each row's `route`, `http_method`, `in_path`,
  `reshapes`, `closed`.
- `routes.py`: `_add` binds `getattr(actions, row.method)`; `on_the_resource`
  serves the rows with no route.
- `tests/test_surfaces.py`: `EXPECTED`;
  `test_every_route_maps_to_a_real_action`.
- `errors.py`: `status_for` gives 404, 413, 400, 503 and 500; no 409 yet.
  `spec/builder.py` lists every browser operation's `responses`.
- `mcp/progress.py`: `HEARTBEAT`, `Watch`, `_tick`, `reporting`.
- `mcp/clients.py`: `request_values` already falls back to
  `get_http_headers()` off a request.
- `urls.py`: `page_of`, `origin_of`, `without_userinfo`.
- `pyproject.toml`: `fastmcp>=4.0.0,<5`, `mcp>=2.0,<3`. `fastmcp[tasks]`
  4.1.4 pins `fastmcp-tasks` 4.1.4, which needs `pydocket>=0.26.1`.
