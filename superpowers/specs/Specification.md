# The selenium-flow spec

What the server does, one area per file. Each requirement is numbered, says one thing, and is true
of the code unless it is tagged *(proposed)*. An agent that reads every file here can rebuild the
server: the requirements and use cases are in the area files, and the glossary and the
architecture are below.

The spec holds no history. Why a requirement is the way it is, and what it replaced, is in the
dated designs and plans in [plans/](../plans/), each of which opens with a History header naming
the requirement ids that hold it now. How to use a feature, in plain English, is on the wiki's
hand-written pages, which link here for the rules. How to set up the repo, run the tests and ship
is in CONTRIBUTING.md.

## Areas

| Area | IDs | Covers |
|---|---|---|
| [Workspaces and sessions](workspaces-and-sessions.md) | WS | Naming a workspace, the record and its store, opening and ending a browser, reaps and reopens, the keep-alive, the session monitor, one call at a time, `workspace://` and `session://` |
| [Session settings](session-settings.md) | SET | `open_session`'s options, where each value comes from, what a workspace remembers, raw capabilities, headless |
| [Auth and roles](auth-and-roles.md) | AUTH | The server token, OIDC on `/mcp`, the admin UI's sign-in, principals, signed links |
| [Surfaces](surfaces.md) | SURF | The capability table, MCP tools and resources, the HTTP routes and OpenAPI document, request headers, errors and status codes, `show` and MCP Apps |
| [Live view and control](live-view-and-control.md) | LIVE | Watching a browser over VNC, a person taking control, refusals, `await_control` |
| [Browser actions](browser-actions.md) | ACT | What each action does: the recipe, selectors and waits, clicks and what received them, the pointer, keys, `url=` |
| [Saved flows](saved-flows.md) | FLOW | The flow document, parameters, running one, sites and paths, `flows_here` |
| [Secrets and scope](secrets-and-scope.md) | SEC | The catalogue, the leash, binding a secret to a field, the scrub of every result and resource |
| [Site data](site-data.md) | SITE | Saving and restoring cookies and storage, the history, the spare tab |
| [Capture](capture.md) | CAP | Console and network capture over BiDi, masking, the capture resources, a call's hint |
| [Workspace files](workspace-files.md) | FILE | Downloads, screenshots, prints, kept files, recordings, file addresses and links |
| [Admin UI](admin-ui.md) | UI | The admin page and its API, the tabs, the event stream, the MCP App shell |
| [Config](config.md) | CFG | Every setting, its three spellings, precedence, validation, the Settings tab |
| [Plugin](plugin.md) | PLG | The `plugin/` folder: the embedded skill, the Skills extension, prompts, agents and the agents extension |

Work not built yet is in a `## Proposed:` section at the end of an area file: several sessions in a
workspace in WS, SURF, ACT, LIVE, FLOW, CAP and UI, and ownership and roles in AUTH and SURF.

Area files avoid the names of the wiki's top-level pages. A GitHub wiki addresses a page by its
basename, ignoring case and folder, so `specs/secrets.md` would answer to the same address as
`Secrets.md`.

## Ids

- An id is the area's prefix and a number: `WS-12`. Numbers count up within an area and are never
  reused. A removed requirement leaves a gap.
- A requirement that is not built yet is written like the others and tagged *(proposed)*. The tag
  comes off in the pull request that builds it. A proposed requirement that replaces a built one
  names it.
- A behaviour change edits its area file in the same pull request.
- Requirements cite each other by id, and code by symbol name (`Workspaces.act`), never by line
  number.
- Statements only: present tense, no dates, issue numbers or history. Public repo: no hostnames
  or personal names. The maintainer is Dr K, and examples use `example.com`.

## Glossary

The words below mean one thing each, here and in the code.

- **Workspace.** The box a caller names, with `?workspace=` or the `Sf-Workspace` header. It holds
  flows, files, site data, history, capture and the settings it opens browsers with. It is never
  deleted; it expires `workspace.ttl` seconds after its last use.
- **Session.** The live browser open in a workspace: at most one at a time, started by
  `open_session` and ended by `end_browser`, the admin's End or the Grid's reaper. It holds the
  Grid's WebDriver session, whose id is `session_id`. An idle workspace has no session. Elsewhere
  the word means only the Grid's session or the MCP transport session.
- **Record.** What the store keeps per workspace (`workspace/store.py`): the `session_id` when a
  browser is open, the browser it asked for, the settings a caller passed and the page it was on.
  It never holds a browser.
- **Grid, node.** Selenium Grid, which owns every browser. A node runs browsers and films and
  serves VNC for them.
- **Reap, reopen.** The Grid ends a browser that has been idle for its node's session timeout. The
  next call reopens one with the stored settings, at the last page, restores site data, and says
  so in the result's `reopened`.
- **Keep-alive.** The monitor pings a browser for `session.keep_alive` seconds after its last call,
  so a pause between calls does not lose it.
- **Monitor, bus, owed.** The session monitor announces `session.opened` and `session.ended` on an
  in-process bus, and watches a session while something is owed on it: a recording, capture, a
  person's control or the keep-alive.
- **Surface.** How a call reaches an action: `mcp` (a tool on `/mcp`), `http` (a route, mostly
  under `/browser`) or `flow` (a step of a running flow). Every action is both a tool and an
  endpoint, from one row of the capability table, and a flow step names a tool.
- **Capability.** A row of `core/capabilities.py`: one browser action, with its tool name, route,
  annotations and response schema. Unrelated to WebDriver capabilities, which are the
  `capabilities` object `open_session` sends to the Grid.
- **Action, recipe.** An action is a method of `core.actions.Actions`. The recipe
  (`core.recipe.Recipe.run`) is the road every action takes: check its arguments, reattach to the
  browser, go to `url` if one was named, wait for the element, act, report the page.
- **Selector.** How an action names an element: `{"xpath": ...}` or `{"css": ...}`, one of the
  two.
- **Flow.** A saved YAML document of steps, each a tool call with its arguments, plus the
  parameters a run takes. `run_flow` runs every step server-side, in one call.
- **Place, `flows_here`.** A flow's `sites` and `paths` say where it applies; a path may name a
  hash route after `#`. When a call leaves the browser on a page, its result's `flows_here` names
  the flows that apply there.
- **Site data.** The cookies, localStorage and sessionStorage a workspace keeps for the sites it
  used, saved by `save_site_data` and restored before a new browser's first page. Read and written
  over BiDi through the spare tab, a tab that stands on an origin without loading the site.
- **History.** The pages a workspace's browsers have reached, kept with its site data.
- **Capture.** The console and network traffic of a browser opened with `capture=true`, heard on
  the monitor's BiDi connection, masked, and kept per workspace for `capture.ttl` seconds. A
  call's result carries a `page` hint counting what the page reported while it ran; an error
  carries it as one sentence.
- **Recording.** The video of a browser opened with `record=true`. The Grid films it, the
  operator's transport drops the file in the inbox (`recording.dir`), and the collector files it
  into the workspace.
- **Files.** A workspace's four sections: Downloads (the browser's, on the Grid), Screenshots,
  Recordings, and Files (kept on purpose, with `keep_file`, or by `print`). A signed link opens
  one without a header.
- **Secret, leash.** A secret is a directory of files, one per key, on `secrets.dirs`, or an entry
  in the config file. Its leash, `allowed_urls`, is the origins it may be typed on. An agent types
  one with `write(secret={"name": ..., "key": ...})` and never sees a value.
- **Scrub, marker.** Every result, error and resource is checked for the values of the secrets in
  scope on the origins the call touched. A value found is replaced by the marker
  `[secret:<name>/<key>]`.
- **Live view.** The admin UI's Live tab: the browser's screen over the node's VNC, proxied by this
  server behind the admin sign-in and drawn with noVNC.
- **Control.** A person in the live view takes the browser. It is requested, then granted once the
  calls ahead have finished, then handed back. While it is held, every call that would change the
  browser is refused, and `await_control` waits for the hand-back.
- **Principal, door.** A principal is who a verified caller is: the operator (the server token) or
  a subject (a JWT from the configured OIDC issuer). A door decides which credentials a route
  accepts.
- **Admin.** Whoever holds the token, or an admin-UI sign-in whose roles include one of
  `oidc.admin_roles`. The admin sees every workspace.
- **Skill, prompt, agent.** What `plugin/` ships and the server serves: the skill at
  `skill://selenium-flow/SKILL.md`, prompts a person picks, and agent definitions through the
  agents extension.
- **MCP App, `show`.** `show(uri)` draws one resource inside a client that can show UI, using the
  app shell built from `ui/`.
- **Mirror.** `list_resources` and `read_resource`, two tools that read resources for a client
  that cannot.

## Architecture

One Python package, `kubed/selenium_flow`, served by FastMCP over stdio or HTTP. It holds no
browser: each browser lives on the Grid, and a workspace's name leads back to it. It runs as one
replica, because the MCP transport session lives in its memory.

Beyond the MCP transport session, a replica holds in process memory, whatever the record store is:
the per-session lock, the monitor's watches and bus, capture buffers and held BiDi connections,
live-view tunnels, control episodes and Docket's tasks. A second replica would let two calls drive
one browser and would watch nothing the first opened.

| Package | Responsible for |
|---|---|
| `server.py`, `main.py`, `config.py` | Loading the settings and wiring every part below into one FastMCP app |
| `core/` | The browser actions (`actions.py`), the recipe, the Grid client (`browser.py`), the capability table, element probes, the pointer, keys and the page JavaScript in `js/` |
| `workspace/` | Which browser a caller means (`workspaces.py`), the record store, session settings, the per-session lock, the call bracket (`calls.py`), the current origin and the secret scrub |
| `mcp/` | The MCP surface: tools, resources, the mirror, prompts, the skill and its extension, agents, `show` and MCP Apps, completions, progress and long waits, and the middleware for failures, control notices and scrubbed resources |
| `http/` | The HTTP surface's shared parts: auth and doors, the one request answer, files and signed links; `http/admin/` is the admin UI's page and API |
| `routes.py`, `spec/` | The HTTP routes for every capability and the OpenAPI document built from the same table |
| `flows/` | Flow documents, their store (which also holds the workspace's files), places, parameters, the run and its step loop, and the run's redaction |
| `monitor/` | The session monitor and its event bus |
| `bidi/` | The one WebDriver BiDi client: a connection per browser on an event loop, and the channel threads drive it through |
| `capture/` | Capture's buffers, masking, Chrome's replay alignment and the views readers get |
| `site_data/` | The site data snapshot, its BiDi transfer and the spare tab |
| `live/` | The VNC tunnels, the RFB gate, control, the pages a person reaches, and the audit line |
| `recordings/` | The collector that files each finished video from the inbox |
| `secrets.py`, `binding.py`, `redaction.py` | The secret catalogue, the rule for binding a secret to a field, and every spelling of a value with the scanner that finds it |
| `names.py`, `urls.py`, `errors.py`, `faults.py`, `principal.py` | Naming rules, URL and origin rules, what a failure means as a status, the package's own exceptions and messages, and the principal |

`bidi/`, `capture/`, `live/`, `recordings/` and `redaction.py` import no Selenium and no protocol
layer; `tests/test_boundaries.py` holds each layer to its imports.

### How a tool call travels

1. A client sends `tools/call` to `/mcp`. FastMCP's bearer middleware has already checked the
   token or JWT through the `/mcp` door (`http/auth.py`) and attached the principal.
2. MCP middleware runs around the call: `clients.Carry` carries the caller's workspace to a
   task's worker, `control.Notices` adds a control notice to the result, and `failures` turns an
   exception into the one line a caller reads and the line the log writes.
3. The tool's declaration in `mcp/tools.py` gives its schema and description. Its body comes from
   its capability row and calls `Workspaces.act` with the caller (`clients.caller()`, which reads
   the workspace name from the header or query). A `write` with a secret goes through
   `secrets.perform_write` instead, which ends in the same bracket.
4. `Workspaces.act` resolves the record to a live `session_id`, reopening a reaped browser.
5. `Workspaces._said` takes the session's lock (`workspace.locks`), notes the origin, and opens the
   call with `Calls.begin`, which refuses it with `faults.Controlled` while a person holds the
   browser.
6. The capability's `Actions` method runs `Recipe.run` against the Grid (`core/browser.py`).
7. `Calls.end` closes the call: it tells the monitor, publishes `call.finished` and, with capture
   on, returns the call's `page` hint. The scrubber then replaces any secret value in scope with
   its marker. `Calls.begin` has already asked the monitor to keep the session alive.
8. Back in `Workspaces.act`, the record is touched with the page reached, `flows_here` and
   `reopened` are added, and site data is saved when the call asked for it. The result returns
   through the middleware to the client.

An HTTP call takes the same road from step 3: `routes.py` mounts the same row, `http/answer.py`
reads the body and maps a failure to its status (`errors.status_for`), and `Workspaces.act` runs
with `surface="http"`. A flow step runs inside `run_flow`'s own call, through `flows/engine.py`,
with `surface="flow"`.
