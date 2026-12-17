# Workspaces and sessions

A caller names a workspace, and the server hands it the browser that name holds. The workspace
lasts: a record, a flow library and files, under one name. A session is a live browser open in it,
held on the Grid: a workspace holds an ordered list of sessions, the first of them main (WS-81).
Its settings are in [session-settings.md](session-settings.md), and the headers that carry them in
[surfaces.md](surfaces.md).

## Use cases

- An agent names `?workspace=research-bot` in its MCP URL, calls `open_session`, and after a
  reconnect or a week gets the same browser back at the same page.
- An agent is away ten minutes and its browser waits. Away an hour, the next call reopens one
  where it was, and its result says the old one was replaced and why.
- An operator ends a browser from the admin UI, and the caller's next `open_session()` carries on.
- A workspace with saved flows, unused for a month, is still on the admin list as dormant, and its
  folder is still there. One a caller tried once and left, holding only screenshots, is off the
  list a day later, and the next list read deletes its folder.

## Naming a workspace

**WS-1.** A request names its workspace with the query parameter `workspace` or the header
`Sf-Workspace`. `X-Workspace` is an alias read as `Sf-Workspace` only when `Sf-Workspace` gives no
non-blank name, so when both are sent `Sf-Workspace` wins, even with a different value. Values are
trimmed and blanks dropped. `named_by` is `header` for either header. `Caller.from_request` reads
the request once, at the edge. Over stdio the name is `stdio`. `Context.session_id` is never a name.

**WS-2.** The alias counts as a header in every other rule. A header and the query parameter
together are refused with `BOTH`, and one place giving two distinct values is refused with "the
request names two workspaces: a, b". A refusal is raised when the name is first asked for
(`Caller.name`, `Caller.library`), so a call that needs no name runs, and listing tools and the
handshake still answer.

**WS-3.** A name matches `names.NAME`: letters, digits, dots, dashes and underscores, starting
with a letter or digit, 64 characters at most. Case is kept, so `Desk` and `desk` are two
workspaces. `stdio` and `global` are refused to a caller (`RESERVED_WORKSPACES`). A name is never
rewritten.

**WS-4.** An unnamed request is refused with `UNNAMED`, a 400, by anything that needs a
workspace. The flow library is the exception: an unnamed caller reads the shared `global` library,
which nobody may write (`Caller.library`). `X-Session-Key` names nothing: alone it leaves the
request unnamed, and beside a name it is ignored. `?session=` names no workspace: alone it leaves the
request unnamed, and beside a name it pins a session (WS-82). A retired `X-` setting header is
refused in place of the name (SURF-10).

**WS-5.** A client-sent `sf-carried-workspace`, `sf-carried-session` or `sf-carried-principal`
header names nothing: no tool runs as a task, so nothing reads them (PROT-42).

**WS-6.** No MCP tool or `/browser` endpoint takes or returns a Grid session id. The open's result
drops it, with what was sent and what ran (`OPEN_PRIVATE`). The admin API may show it.

**WS-55.** Nothing on the MCP surface lists workspaces. No tool or resource returns more than
the caller's own, and `workspace://current` is that shape. The admin's view of every workspace is
HTTP routes and the UI, never a tool or a resource: there is no `grid://sessions` resource and no
`browser_sessions` tool.

**WS-56.** A workspace name is an address, not a credential. A caller holding the token, or a valid
JWT, who knows a name reaches that workspace; a session in it is reached only by its holder's subject
(WS-84).

## The record and its store

**WS-7.** The store keeps two kinds of record (`store.engine`), never a browser. A workspace's
record, under its name, holds `sessions` (WS-81), `history`, `main_moved` (WS-86) and `used_at`
(WS-95). A session's record, under `<workspace>/<name>`, holds `holder` (WS-84), `session_id` (""
when no browser is open), `opened_at`, `settings`, `set_by`, `site_data`, `reopened`, `called_at`,
`pinged_at`, `opened_by`, `grid_timeout`, `window_seen`, `sent`, `ran` and `ended`. A session's
page, `url`, is its top entry in the workspace's `history`.

**WS-8.** The backend is `memory` or `redis`, as `store.engine` says (CFG-12), and `from_settings`
in `workspace/store.py` builds it: a `MemoryStore`, or a `RedisStore` with no client. That client is
kubed-mcp's `Redis.sync_client()`, one per process and configured by the `redis` section ([quick-mcp
RDS-5][redis]), and `WorkspaceStoreComponent` binds it when serving starts (RUN-4). A store handed
to `SeleniumMCP` keeps the client it has. A Redis that cannot be reached fails the start (CFG-34);
it never falls back to memory.

**WS-9.** Every write of a workspace's record sets its expiry as WS-94 says: now plus
`workspace.ttl` (default 86400 s) unless its keepers keep it longer. A session's record lasts as
WS-87 says. A read never moves it, and the admin's End and End all write no workspace record, so
they do not move it either. Memory treats a lapsed entry as absent and purges lapsed entries
whenever `records()` runs, and Redis expires them with `EX`. A workspace nothing keeps expires, and
once its folder has been untouched for `workspace.ttl` it is buried (WS-98); the next call that
names it starts a new record.

**WS-10.** Every write is a compare-and-set against the record as it is at write time. Redis
retries under `WATCH` up to ten times, then raises `StoreConflict`. A Redis key is the store's
prefix plus the name. The prefix is kubed-mcp's `mcp.store_prefix`, which is `store.prefix` or the
server's name, then `:workspace:` (`WORKSPACE_NAMESPACE`): `selenium-flow:workspace:` by default
([quick-mcp STO-21][store], RUN-18). `records()` scans the prefix, reads with one `MGET` and skips
the `pointer:` and `tabs:` keys.

**WS-11.** A stored record is read tolerantly (`Workspace.from_json`, `Session.from_json`):

- anything but a JSON object is a miss;
- a field of the wrong type reads as empty: `grid_timeout` is read only as a positive int and
  `called_at` and `opened_at` only as a finite non-negative number that is not a bool;
- a record whose `set_by` does not name a known source for exactly its settings' keys keeps no
  settings and no `session_id`;
- a workspace's record with no `sessions` key is the shape before WS-81, moved as WS-90 says.

## Opening a session

**WS-12.** `open_session` (`POST /browser`) is the only place a browser is created. A call needing a
browser in a workspace with no session open raises `faults.NoSession`, a 400 telling the caller to
call `open_session`. A detached record reads the same as none.

**WS-13.** An open runs in this order:

1. Settings are resolved and checked ([session-settings.md](session-settings.md)).
2. An explicit `url` is checked by `allowed_navigation`.
3. It is refused with `faults.Controlled` (409) while a person holds the held browser
   ([live-view-and-control.md](live-view-and-control.md)), unless the open joins (WS-85).
4. The browser this session holds is ended (WS-18), unless the open joins it (WS-85); no other
   session's is (WS-51).
5. The new browser opens at `url`, else at the remembered page unless `fresh`.
6. The record is bound.

A rejected argument costs the held browser nothing. `restore_site_data=false` erases saved site
data in the bind, so a losing open erases nothing.

**WS-14.** The bind is one atomic create-or-update (`Workspaces.remember`). A record that already
names a browser other than the one this open replaced was bound by a concurrent open. That browser
is kept, this one is quit and announced `ended` when the quit is confirmed, and its caller is answered with the kept one and
a `note`. A bind writes `session_id`, `opened_at`, `settings`, `set_by`, `grid_timeout`,
`window_seen`, `sent` and `ran`, clears `ended` and any held notice, and keeps the rest.

**WS-15.** `grid_timeout`, the node's idle timeout in whole seconds, is read at every open and
reopen by `Grid.session_timeout` (GRID-12, GRID-14) and stored. A failure reads as `None`, is
logged at info by type without the id, and never fails the open.

**WS-16.** Once bound, the session is announced `session.opened`. An open without capture
discards what the workspace captured ([capture.md](capture.md)). The result is in SET-44.

## Ending a session

**WS-17.** `Workspaces.end_browser` is the one place a browser is ended: the caller's `end_browser`
(`DELETE /browser`), the admin's End (`DELETE /admin/workspaces/{key}/session?session=<name>`,
which always names the session, UI-33) and an open
replacing a browser. It is refused while a person holds the browser, except the admin's End, which
releases control by ending the session.

**WS-18.** `Workspaces.end_browser` takes no turn. In order, it:

1. sets the browser's ending flag (WS-40);
2. sends `DELETE /session/{id}`, a 404 counting as done;
3. detaches the record only if it still names that browser, writing
   `ended = {"at", "by": "caller" | "admin"}`;
4. forgets the browser's origin and secret forms;
5. announces `session.ended` with cause `ended`, only when the quit was confirmed. A quit that failed
   announces nothing and releases the browser's keep-alive, so the Grid's idle timeout can end it.

With no session open it does nothing. A detached record keeps its settings and sources, history,
site data, `grid_timeout`, `window_seen`, `sent` and `ran`, so the next `open_session()` carries
on. `end_browser` answers `{"success": true, "workspace": <name>}`. The admin's End answers
`{"success": true, "key", "session_id"}`, with `session_id` null when none was open.

## Reaps and reopens

**WS-19.** Every agent call resolves its browser through `Workspaces.resolved`: `act` (both
surfaces), the bound write (`secrets.perform_write`) and a flow run (`flows/api.run_for`). With a
session attached it asks `Grid.is_alive`, which reads any answer but `invalid session id` as alive
(GRID-10).

**WS-20.** A browser found gone is reopened in the same call:

- the stored settings are replayed with their sources (SET-17, SET-18), and a remembered
  capability key that has become owned is refused (SET-34);
- the browser opens at the remembered page, with saved site data restored;
- the old id is announced `ended` (`lost`) and the new one `opened` with `reopened` true once
  bound;
- `opened_by` is kept, and a recorded reopen notes a new recording.

Two calls that find one browser gone leave one new browser, and both drive it (WS-14).

**WS-21.** The cause is judged before the reopen, as WS-71 measures it. The log line names the
cause, and the bus still says `lost`.

**WS-22.** Every reopen holds a notice on the record, `reopened = {"browser", "cause",
"report"}`, whether or not site data came back. `Workspace.notice` reads it only while the record
holds that browser, and one without a valid cause reads as `reaped`. The first successful result
from that browser carries `"reopened": {"cause", "message"}`, `message` being the fixed sentence
`faults.REOPENED[cause]`, with `site_data` beside it when a report came back. The notice is then
cleared.

**WS-23.** A call that fails after a reopen carries the notice on its error, once, as
`faults.reopen_note`: the same sentence, then "Saved site data was put back for N site(s)." when N
is not zero. The order of notes on an error is ERR-16. A result that fails after its touch puts
the notice back, and its error carries it. `Workspaces.failed` never raises.

**WS-24.** A paste and a flow run's flush before a save step leave the notice held; a run says it on
its own result or error. The hand-back summary of LIVE-30 carries `reopened`. `open_session` never
carries it. An open that replaces the browser drops a held notice (WS-14), and a join leaves it
held for the next action (WS-85).

## After a call

**WS-25.** `Workspaces.settle` is the one record write after an action. It records the page (the
result's URL, the pages a run reached, or none when the URL is withheld), stamps `called_at`, and
slides the TTL whether or not a page is recorded. When the record names another browser than the one
that produced the result, it only stamps `called_at`. A flow step does not touch; the run does, with
every page it reached. A failed call stamps `called_at` too. `resize` stores the new width and
height in the settings as the caller's, so a reopen replays them (`Workspaces.reshape`).

## The session monitor and its bus

**WS-26.** One `monitor.Monitor` and one `monitor.LocalBus` live in the process. The bus carries
three kinds (`monitor.events.EVENTS`), and every field is a `str`, `int`, `float`, `bool` or
`None`:

| Kind | Fields |
|---|---|
| `session.opened` | `workspace`, `session_id`, `browser`, `grid_timeout`, `reopened`, `at` |
| `session.ended` | `workspace`, `session_id`, `cause`, `at` |
| `call.finished` | `workspace`, `session_id`, `browser`, `tool`, `surface`, `outcome`, `started`, `duration` |

**WS-27.** `session.ended` has three causes: `ended` (this server quit it and the Grid confirmed),
`gone` (the listing stopped showing it, WS-32) and `lost` (a call found it gone, WS-20). It is
published at most once per `session_id`, remembered for the last 4,096 ids.

**WS-28.** `session.opened` is published for every open and reopen, after the bind, for the browser
the workspace kept. `call.finished` is published once per call by `Calls`: by `Calls.end` for a call
that takes a turn, and by `Calls.timed` for one that takes none (WS-40), whose event carries
`session_id` `""`. Every `call.finished` has `outcome` `ok`, `4xx` or `5xx` by the error's status.
The admin page always hears it (UI-34). The `metrics` subscriber hears it when `telemetry.otel`
is on (RUN-32).

**WS-29.** Publishing never blocks. From a worker thread an event is handed to the loop. On the
loop the handler runs after `publish` returns. Before `start` an event is delivered inline, and
after `stop` it is dropped. Each subscriber has a queue of 1,000, and an event that does not fit
is dropped, counted and logged once a streak. A handler that raises is logged by type once a
streak, and the others still hear. `subscribe` refuses an unknown kind. `session.ended` is heard
by the recordings collector, the live view's tunnels, the secret scrub (`Workspaces.browser_ended`)
and the admin page. `session.opened` is heard by the admin page. `call.finished` is always heard
by the admin page, and by the `metrics` subscriber when `telemetry.otel` is on.

**WS-30.** A session is watched while something is owed on it: `recording`, `capture`, `control` or
`keepalive`. A watch for an id already ended is ignored. A watch owing nothing is dropped and its
connection closed. `Workspaces` without a monitor announces nothing, and a monitor that raises never
fails a call (`calls.told`).

**WS-31.** The monitor's task runs only while a watch exists. Each look takes one `GET /status`
(`Grid.listing`, GRID-12) in a worker thread, shared by every watch, and refreshes each listed
watch's timeout. The next look is 30 s later, sooner for the nearest connection deadline, hold
retry or ping due, and at once on a touch or a dropped connection.

**WS-32.** A watched session is `gone` when either of these holds:

- two listings in a row, both taken after the watch began, each show a node and do not list it;
- one such listing, taken after its connection dropped.

A failed listing says nothing. A listing with no nodes says nothing until such listings have run
unbroken for the watch's timeout (else 300 s) plus a tick, counted from the later of the run's
first listing and the watch's start. After that each is a miss.

**WS-33.** A connection is held only for a reason that names BiDi events (`capture`, `control`), and
closed at the watch's deadline, its last touch plus its timeout, unless a call is in flight.
`calling` and `called` (from `Calls.begin` and `Calls.end`), an attach and `Monitor.touch` are
touches. What a connection carries is in [capture.md](capture.md) and
[live-view-and-control.md](live-view-and-control.md). Nothing in `monitor/`, `workspace/calls.py` or
`Workspaces` logs a Grid session id; a failure is logged by type. `monitor/` imports no protocol
library and no Selenium, and gets the Grid as callables (`tests/test_boundaries.py`).

**WS-34.** The lifespan starts control, the bus, the monitor and the collector, and stops control,
the collector, the tunnels, the monitor (closing every connection), the bus and the scrubber.

## The keep-alive

**WS-35.** `session.keep_alive` is how long a browser is kept alive after its last activity: 900 s
by default, 0 to 3600, 0 for off ([config.md](config.md)). It is never an open's default.

**WS-36.** With it on, the monitor owes `keepalive` on every session at its open and reopen
(`Monitor.opened`) and at the start of every call that takes a turn (`Calls.begin`), so a session
opened before a restart is kept from its next call. `keepalive` has no events, collector or sink and
never holds a connection; the monitor refuses to be built with any of them for it.

**WS-37.** A kept session is pinged with `Grid.ping` (GRID-11) once
`max(touched, pinged) + ping_interval(timeout)` has passed. For a node timeout `t` the interval is
`max(60, min(0.8 t, t - 60))`, and 240 s when the node did not say. No ping is sent past the window
(`now - touched >= keep_alive`), while a call on the session is in flight, or after a ping found it
gone. Pings run one at a time, inside a look.

**WS-38.** A ping is not a touch: it moves neither the window nor a connection's deadline. A ping
answering gone stops that watch's pings and nothing else, and only the listing announces `gone`. A
ping that fails is logged by type and tried at the next interval. The watch outlives the window: it
sends nothing and goes on listing until the Grid lists the session gone or it ends. A touch after
the window starts the pings again. A person in the live view touches the session
([live-view-and-control.md](live-view-and-control.md)).

**WS-57.** The server runs no cleanup loop. The Grid expires an idle browser once the keep-alive
stops pinging it, and the store expires a record by its TTL. The only background tasks are waits
that end when nothing is owed: the admin broadcast while a page listens, the recordings collector
while a recording is owed, the session monitor while a session is watched, and a Control grant's
poll while a request waits. A workspace is buried (WS-98) when a page loads the admin list
(`GET /admin/workspaces`), when the admin's open names it (that name only), and when an open names
it; never on the broadcast's rebuilds, a header, or a loop of its own.

## One call at a time

**WS-39.** A call that drives a browser holds that browser's turn (`locks.driving`, keyed by
Grid id) from before `Calls.begin` to after its result is scrubbed, and a second call on it waits,
with no timeout of its own. The holders are `act`, the bound write, each flow step, a paste and
the hand-back's page read (LIVE-33). `Recipe.run` takes the turn again in the same thread. The turn is
reentrant and fair (each wait takes a ticket), lives only while held, waited for or under a flow
run, and is process-local.

**WS-40.** `open_session`, `end_browser` and reads of the record take no turn, except a join with a
`url`: its navigate takes the session's turn (WS-85). `end_browser` sets the hold's ending flag: a
running `assert` raises `cancel.Ended` at its next poll, a driver failure under an ending is
answered as the ending, and a call queued before the end raises it at its turn without touching
the browser. `Ended` is a 404. `locks.behind` marks a queue without holding a thread
([live-view-and-control.md](live-view-and-control.md)).

**WS-58.** A waiting call holds one of the 40 worker threads that FastMCP's sync tools and
Starlette's routes share (anyio's default limiter), and it does not notice its client giving up.
About 40 calls queued on one session stall every other workspace, `end_browser` and `/ready`. The
limit is not raised.

## The Grid client

**WS-41.** `core.browser.Grid` is the Grid client. Its pools, retry and timeouts are GRID-4,
GRID-6 and GRID-14.

**WS-42.** `Grid.quit` is `DELETE /session/{id}`, a 404 being success. `Grid.listing` is GRID-12.
`Grid.bidi_url` and `Grid.vnc_url` are derived from `grid.url`, never from the session's
capabilities (GRID-5).

## `workspace://current`

**WS-43.** `workspace://current` (`GET /browser`) answers `workspace`, `named_by`, `principal`,
`browser`, `url`, `live`, `recording`, `capture`, `capturing`, `in_frame`, `window`,
`tabs` (WS-76), `control` (WS-91), `grid_timeout`, `version`, `store`, `settings`, `tags` (FLOW-57), `guidance`
(PLG-60) and `config` (WS-66), and `flows_here`, `captured`, `site_data` and `config_url` when they
apply, and
`session`, `main` and `sessions` (WS-89). Its parts are
served one at a time (WS-64). A workspace with no record answers `live` false and empty values.

- It is scrubbed as a resource is ([secrets-and-scope.md](secrets-and-scope.md)).
- Reading it never opens a browser.
- `live` asks `Grid.is_alive` when a session is attached.
- While live, `in_frame` and `window` are read from the browser. A failure there leaves `in_frame`
  null and `window` as stored.
- `grid_timeout`, `version` and `window` outlive the session.

## The two schemes

**WS-44.** A URI's scheme says whose data it is. `workspace://` reads the workspace and the
caller's own session (WS-73): `files` and its folders are the workspace's; `current`, `site-data`,
`console` and `network` are the caller's session's. `session://` is a session's:
`session://downloads` and `session://downloads/{name}` are the caller's own session's downloads
([workspace-files.md](workspace-files.md)), and `session://{name}/…` reads a session by its name
(WS-73). A downloads read with no browser open in that session is refused with
`faults.NoSession`, "no session is open in this workspace; a download lives only as long as the
browser that took it", never answered empty: over MCP the miss with that reason (SURF-50). The
four schemes are resource libraries (SURF-49).

**WS-45.** A moved URI is refused with its new spelling by `names.retired_uri`, in `show`,
`read_resource`, `keep_file` and `upload_file`, and when the URI is read directly
(`session://console`, for one), so a saved flow names its own fix; saved flows are never rewritten.
A moved root that the `session://{name}` item takes for a session's name, such as
`session://current`, `/console`, `/site-data`, `/files` or `/network`, is the miss ``Resource not
found: 'session://current': `session://current` is now `workspace://current` `` when no session has
that name. `names.MOVED` is tried in order, and the first prefix matching the URI, or the URI
followed by `/` or `?`, answers:

| Given | Answer |
|---|---|
| `workspace://files/downloads[/…]` | is now `session://downloads[/…]` |
| `session://files/downloads[/…]` | is now `session://downloads[/…]` |
| `session://downloads[/…]` | served |
| any other `session://x` | is now `workspace://x` |

## Retired names

**WS-46.** Before anything reads the data directory, `DATA_DIR/sessions/` is renamed to
`DATA_DIR/workspaces/` when only the first exists. Both present, or a rename that fails, stops the
boot. A `sessions` folder in the flat layout (flows, files or screenshots directly in it) is a
workspace and is left alone.

## Sub-sessions

> A session is one of a workspace's ordered list (WS-81): what it is, where its record is kept and
> how long it lasts are [Sessions as a list](#sessions-as-a-list), and WS-82 to WS-84
> decide which session a call reaches and who may use it. WS-85 narrows WS-13's steps 3 and 4,
> and WS-89 overtakes WS-72.

The reasoning is in
[the multiplayer design](../plans/2026-11-13-multiplayer-sessions-design.md), rulings 21 to 36.

**WS-48.** A session's name follows WS-3's rule, and `current`, `downloads`, `console`, `network`,
`files` and `site-data` cannot name one. `open_session` answers `session`, its name, and `main`,
true when it heads its workspace's list (WS-89).

**WS-49.** A call whose `session` argument differs from its pinned session is refused with a 400
that names neither (WS-79). So is a `keep_file` whose `session://{name}/downloads/{file}` address,
with a gateway prefix or without, names one session and whose `session` argument names another
(FILE-25).

**WS-51.** Each session is its own Grid browser. One placement layer gives a session its
browser, and no tool or route knows how. Opening a session never ends another session: WS-13's
step that ends the held browser applies only to the same session. Several sessions in one browser
are not built.

**WS-52.** Each session has its own cookies, storage, downloads, capture, current frame,
current origin and window, since each has its own browser. A new session starts empty: nothing is
seeded from another session.

**WS-54.** A workspace's files, flows, config and history are the workspace's, shared by every
session. History is written to the workspace's record from every session, through its
compare-and-set, so two sessions writing at once lose no entry, and each entry names the session it
happened in (`session`: the session's name). A session's page is its own newest entry, and a save
reads only its own session's sites (SITE-11).

**WS-59.** A session's record holds its settings and saved site data; its last page is its
newest entry in the workspace's history (WS-54). None of it is written to `workspace.yaml`. Settings are each session's own: a session opens from
the server's config, the headers and its call, never from another session's settings.
`save_site_data` saves into the calling session's record, and a session reopened after a reap
restores its own (SITE-37).

**WS-73.** A session's data is read by its name: `session://{name}` is its context;
`session://{name}/console`, `/network`, their narrowed paths (`/console/{level}`,
`/console/{level}/{pages}`, `/network/failed`, `/network/xhr`, `/network/{filter}/{pages}`; CAP-41)
and `/network/{id}` its capture; `/site-data` and `/site-data/{site}` its saved site data; the
folder `/downloads` and `/downloads/{file}` its downloads. Each answers as its caller's-own twin
does: `workspace://current`, `workspace://console`, `workspace://network` and their paths,
`workspace://site-data`, `workspace://site-data/{site}`, `session://downloads` and
`session://downloads/{name}`, which answer for the caller's own session as a call that names none
reaches it (WS-83). The literal `session://downloads/{name}` wins over `session://{name}/…`, and no
session can be called `downloads`. A name with no session is the miss `no such session in
workspace '<workspace>': workspace://current lists them` (SURF-50). Reading, by either form, makes
no record.

**WS-79.** A URI a result hands back reads the session the call acted in. It is the `workspace://`
or `session://downloads` form when that session is the caller's own (WS-73), so a call that names no
session, and every call on a pinned connection, hands back what it always has; otherwise it is the
`session://<name>/…` form, `default` included. This holds for a call's `page.see` (CAP-53),
`save_site_data`'s and a restore report's `uri` (SITE-16), `network_body`'s `uri`, a downloads
listing's `uri` and its entries' `uri` and `keep_with` (FILE-25; the listing `show` draws and the
route answers), the rows of a downloads folder's `_index.md` (FILE-28), `keep_file`'s `from`, and
the `site_data` of a session's context. An error's text never names a sub-session (WS-82), since
error texts are logged: where one points at a session's data, it gives the `workspace://` form and
the `session://{name}/…` form with `{name}` written as is.

**WS-80.** A blank `session` argument counts as not given, as every blank optional argument does
(SURF-25): the call reaches what WS-82 reaches without it.

**WS-74.** `end_browser` ends the caller's session's browser and keeps its record. The
admin ends any session's browser (`DELETE /admin/workspaces/{key}/session?session=`), or every
session's at once (`POST /admin/workspaces/{key}/end-all`, which answers how many ended). Either
keeps every record, and ending one session leaves the others' browsers open.

**WS-75.** Nothing caps a workspace's sessions. An open that finds no free browser
waits and fails as the Grid says, as any open does today.

**WS-78.** Only `open_session` opens a browser, for any session. A call that names a
session with no browser, or a session with no record, is refused with `faults.NoSession`,
saying `open_session` opens it, so a mistyped name never starts a browser; a call that names the
caller's own session by its own name (WS-82) reaches it as WS-83 says.

## Sessions as a list

The reasoning is in [the sessions-list design](../plans/2026-11-27-sessions-list-design.md). Main
is a place in a list, never a kind of session: every session works the same way.

**WS-81.** A workspace holds an ordered list of sessions, empty until the first
`open_session`. Every session is stored the same way, as its own record at `<workspace>/<name>`;
the workspace's record keeps the list (`sessions`, the names in order), its history, the pending
notices of moves off the head (`main_moved`, WS-86) and nothing of a browser's. The session at the
head of the list is the **main** session. Main is a label: no call is ever sent to a session
because it is main, and a session alone in its workspace is main whatever its name. Every other
session is a sub-session only because another heads the list. The first session opened heads the
list, until an open moves another to the head (WS-86).

**WS-82.** A session's name is, first match wins: the session pinned on the connection
(`Sf-Session`, `?session=`), the call's `session` argument, and the caller's own name. The caller's
own name is its token's `preferred_username` when that is a valid name (WS-3), else its subject.
A JWT's own name is never `admin` or `default`: a username or subject that is one of them is passed
over. The server token is the subject `admin`, named `admin`. A server with auth off, and stdio,
are one subject named `default`, because nothing names it. `default` means only that; it says nothing about
a session's place in the list. A JWT's subject is its `sub`. A JWT with no `sub` has the subject
`preferred_username:<name>`, and one with neither is refused (401), as is one whose `sub` is
`admin` or `default` or starts with `preferred_username:`. Only auth off and stdio are
`default`. An own name that is not valid either way is refused with a 400 asking for `session` or a
pin.

**WS-83.** A call that names no session acts in its caller's own session, the one WS-82 names for
it. Two callers with different subjects that name nothing each reach their own. When that session
has no record nothing is made: a call that needs a browser is refused as WS-12 says, and a read
answers as WS-43 does.

**WS-84.** A session is held by the subject that opened it, kept on its record as `holder`. A call
from another subject that names it, by argument or pin, is refused with a 403 that names neither
subject, `that session is held by another caller`, and nothing is opened or made. Callers with the
same subject share the session and take turns (WS-39), whatever their connection. The server token
and the no-auth subject follow the same rule as an OIDC subject. The admin UI's routes (view, live,
End, End all) are the admin's and are not bound by it. A record with no holder is held by the next
subject that opens it.

**WS-85.** `open_session` adds the session it names to the end of the list when the list does not
hold it. On a session whose browser is live and held by the caller's subject, it joins:

- it answers that session as it is, with `joined: true`;
- it ends, opens and restores nothing;
- `opened_by`, capture and recording stay as they are.

A join with a `url` navigates there, as a call that is refused while a person holds the browser.
Otherwise a join is not refused for control. The call replaces the browser as WS-13 says when it
passes `fresh`, or when a setting it passes resolves to a value other than the live browser's
(`settings.changed`). Header defaults and the config are never compared.

**WS-86.** When `open_session` opens a browser in a session and the session at the head of the list
is idle (it has no record, no browser, or a browser one `Grid.is_alive` finds dead), the opening
session moves to the head and becomes main. The old head stays right behind it, and the rest keep
their order. A head with a live browser is never moved, joining moves nothing, and nothing else
reorders the list. The move is made in the workspace write that follows the bind. It keeps one
pending notice for the old head in `main_moved`, `from → {to, at}`, and writes the old head's record
so that it takes its new place's lifetime (WS-87). In the same write the old head's top history
entry takes the move's time, so SITE-43 keeps it whole for `session.sub_ttl` from the move, as long
as the old head's record lasts. The first result of a call or an `open_session` acting in `from`
carries the notice once, as `main_moved: {from, to, at}` beside `main: false`, with `to` the head
at that moment. Only the write that removes the notice tells it. A resource read never does, and a
call that fails leaves it for the next one. A notice is dropped when `from` leaves the list or moves
to the head.

**WS-87.** A session's record lasts by its place in the list. The head lasts as the
workspace does: `workspace.ttl` after its last use, or as its keepers say (WS-94).
Every other session lasts `session.sub_ttl` after its own last use, and leaves the list when it
expires. A session that moves takes the lifetime of its new place. Every session's call writes the
workspace's record, and a write of the workspace's record also slides its head's expiry, so the
head never expires while any session is in use.

**WS-88.** Every session has `last_used`, the latest of its `opened_at`, `called_at`
and `pinged_at` (WS-70). A session is **active** while its browser is live and **idle** otherwise.

**WS-89.** `open_session` answers `session`, `main` and `others`, every other session in list
order, present when there are some. `workspace://current` and `session://{name}` carry `session`,
the session they describe, `main`, and `sessions` in list order. Each entry, in `others` and
`sessions` alike, is `{name, main, live, last_used, url, uri, yours}`:

- `uri` is `session://<name>`, which a read's text carries behind a gateway prefix (SURF-49) and
  `open_session`'s structured result does not;
- `last_used` is in epoch seconds, null for a session that never opened a browser;
- `yours` says whether the caller's subject holds it.

Only the reader's own entry has its whole `url`. Every other session's is its origin, path and hash
route, without the query or fragment, which can carry OAuth codes and reset tokens and may be
another subject's (WS-84). A workspace with no record lists no sessions. No surface but the admin
API carries `default` or `label` as a key.

**WS-90.** A workspace's record in the shape before WS-81 (one with no `sessions`) is moved
once: when serving starts, by `WorkspaceStoreComponent` (RUN-4), and at the first read of one
written in that shape since. Its browser's fields move
into `<workspace>/default`, at the head of a new list, held by the record's `owner`, else by
`admin` when `auth.token` is set over HTTP, else by `default`. `owner` and `subs` are dropped. Each
of its sub-sessions keeps its record and its place behind `default`, held by its subject when its
old `label` is set and differs from its name, else held by none, so the next subject that opens
it holds it (WS-84), and every other session with a record follows them. `<workspace>/default` is written only when absent, and each sub-session's
holder only when it has none, before the workspace's record changes shape in its compare-and-set:
a browser opened on the old shape after the move is not carried over. A move cut short at any step
is finished by the next read, and a second move changes nothing. Files, screenshots and recordings
stay where they are: they are the workspace's (WS-54).

## A config for each workspace

The reasoning is in [the workspace config design](../plans/2026-11-14-workspace-config-design.md).

**WS-61.** A workspace can have a config: the file `workspace.yaml` in the root of its
folder, `<data.dir>/workspaces/<name>/`. It is a YAML mapping, and a JSON object reads too. Its
keys are `flows`, which holds `global` (WS-67), and `secrets`, which holds `entries`, the
workspace's own secrets (SEC-76). Any other key, at any level, is refused naming it: `` `<path>` is
not a setting workspace.yaml holds: it holds flows.global, secrets.entries``, or, for a field of a
secret's entry, `` `secrets.entries.<name>.<field>` is not a field of a workspace secret: it takes
description, allowed_urls and keys`` (a key's own fields: SEC-76). The file never holds a secret's value: a secret's key names a
file or a variable, and no key takes a value. With no `data.dir` there is no folder and no config,
and the admin API's config routes answer 409, `this server keeps no workspace folders: data.dir is
unset`.

**WS-62.** The config is read while the server runs. A read goes through a cache keyed by
the file's revision (inode, size and modification time) that holds the parsed result, valid or not,
so a warm read is one `stat` and an edit on disk is seen at the next read. The server's own config
stays as it was read at start ([config.md](config.md)).

**WS-63.** A workspace is kept by its keepers (WS-93). `workspace.yaml`, valid or not, is the
`config` keeper: while the file exists, the workspace's record, and its head session's (WS-87), are
written with no expiry. Saving or removing the file, like every write that adds or removes a keeper,
applies the expiry WS-94 says at once, not at the record's next write. The admin's list of
workspaces shows a kept workspace even when it has no record.

**WS-65.** Only the admin writes a workspace's config, with `GET`, `PUT` and
`DELETE /admin/workspaces/{key}/config` behind the Admin door. No MCP tool and no Token-door route
writes it. The `global` key is refused with a 400, `the shared library has no workspace config`:
no caller is named `global`, so a config there would never apply.
- `GET` answers `{text, config, error, kept, ttl}`, `ttl` being `workspace.ttl`. `text` is the file as written, and null when there is
  none. `config` is WS-66's rows. `error` is the reason the file is refused, else null.
- `PUT {text}` validates the text. Text that does not parse or validate, including YAML nested too
  deeply to parse safely, is refused with a 400 naming
  the reason, and the file stays as it was. Valid text is written whole to a new file renamed over
  the old, so no read sees half of it.
- `PUT` refuses valid text that maps a global secret's name, or a name one of the workspace's temp
  secrets holds, with a 400, one clause per name, and the file stays as it was (SEC-77).
- `DELETE` removes the file, and the config keeps the workspace no longer (WS-63).

**WS-66.** `workspace://current` carries `config`, every setting the file may hold as
`{path: {value, source}}`. `source` is `workspace` when the file sets the value and `default`
otherwise, as the Settings tab's rows say where theirs came from (UI-72). It also carries
`config_url`, the admin UI's view of this workspace's config, when the server knows its public URL.

The `secrets.entries` row's value is each mapping by name, in the file's order:

```json
"secrets.entries": {
  "value": {
    "app": {
      "description": "The app's admin",
      "allowed_urls": ["https://app.example.com"],
      "keys": {
        "password": {"from": "file", "path": "/mnt/app/password"},
        "token": {"from": "env", "name": "APP_TOKEN", "masked": false}
      }
    }
  },
  "source": "workspace"
}
```

- `description` is there only when set, and so is `masked: false`. Keys keep the file's order.
- The row is `{"value": null, "source": "default"}` when the file maps none, `secrets.entries: {}`
  included.
- It never holds a value. A clash with a global secret is not shown here: it is the listing's
  `refused` (SEC-77).

**WS-67.** `flows.global` is a tag filter (FLOW-55) over the `global` library.
- Unset, the workspace is offered every `global` flow.
- Set, a `global` flow the filter does not let through is not offered to the workspace. It is
  missing from the listing, from `flows_here` and from the tags in use (FLOW-56), and reading or
  running it by name answers as for a name in neither library (FLOW-18).
- The workspace's own flows are never filtered, and the admin still sees every `global` flow
  (UI-77).

**WS-68.** A workspace whose `workspace.yaml` does not parse or validate refuses every
MCP call and every Token-door request that names it, `workspace://current` included, and a
folder's `resources/directory/read` and a `completion/complete` too, except a read or listing of
the embedded skill (`skill://`), which holds no workspace data and says how to guide a person to
the fix (PLG-62). The refusal is
a 409: `this workspace's config is invalid: <reason>. An admin fixes it in the admin UI`, followed
by `config_url` when there is one. The admin UI and API still read, edit and delete the file. A mapping
that names one of the server's own credentials (SEC-84) is one of the reasons a config is invalid.
The log names the workspace and the reason once for each revision of the file.

**WS-69.** A config the admin saved applies from the next call that reads it, with
nothing restarted. A call already running finishes under the config it started with.

## Kept, dormant and gone

The reasoning is in [the workspace lifecycle design](../plans/2026-12-16-workspace-lifecycle-design.md).

**WS-93.** A workspace is kept by its keepers. A keeper (`workspace.keepers.Keeper`) answers, for a
workspace's name, a `Keep(kind, count, until)` or nothing: `count` is how many things of its kind
the workspace holds, and `until` the time it stops keeping, in epoch seconds, or none for ever. A
keeper answers nothing once its `until` has passed. The server registers four in a `Keepers`,
in this order, and `Keepers.add` registers another:

| `kind` | Keeps while | `count` | `until` |
|---|---|---|---|
| `config` | the folder holds `workspace.yaml`, valid or not (WS-61); one `lstat` (`Configs.kept`) | 1 | none |
| `flows` | the workspace's own library holds a flow `FlowStore.names` lists (FLOW-13) | the flows | none |
| `files` | Files holds a file `FileStore.files` lists (FILE-4) | the files | none |
| `temp_secrets` | the workspace holds a live temp secret (SEC-79); `TempStore.held`, one `SMEMBERS` and one `MGET`, read live (`TempKeeper`) | its live records, refused ones included | the latest `expires_at` among them |

- With no `data.dir` there is no `flows` or `files` keeper, and `config` keeps nothing. The
  `temp_secrets` keeper is on every server.
- Nothing else keeps a workspace: not its saved site data (SITE-2), downloads, screenshots,
  recordings, history or capture.
- `Keepers.keeps` asks every keeper in order and answers what they hold. `global` is never asked
  and never kept.
- A keeper that raises `InvalidName`, for a name no folder can have or a folder that is a link,
  keeps nothing. The `flows` and `files` keepers raise a folder the store cannot open for any
  other reason than a link (`ELOOP`) or a non-folder (`ENOTDIR`) as its `OSError`. One that raises
  anything else is logged at WARNING by the error's type and keeps
  for ever, `Keep(kind, 0, None)`: a flows, files or temp secrets keeper whose read fails never
  lets a record lapse or a folder go. The config keeper answers False when its `lstat` fails (`Configs.kept`), and
  the folder guard (WS-98) still protects an unreadable folder.

**WS-94.** A workspace's record, and its head session's (WS-87), take their lifetime from
`Keepers.lifetime` at every write (`_Writes._lifetime`), with the store's own time, a
`MemoryStore`'s clock or the system's for Redis:

- no expiry at the first keep with no `until`: the keepers are asked in order and stop there, so a
  workspace with a config costs one `lstat` per write;
- else, when a keep has an `until`, `workspace.ttl` or the seconds to the latest `until`, rounded
  up, whichever is longer;
- else `workspace.ttl`.

Every write that can add or remove a keeper then calls `WorkspaceLayout.retained`, which the server
sets to `store.retain`, so the record's expiry follows at once, not at its next write:
`WorkspaceLayout.write_config` and `remove_config` (which `Configs.save` and `Configs.remove` use),
`FlowStore.save`, `write_text` and `delete`, and `FileStore.write_file`, `create_file`, `move_in`
and `delete_file` in Files only. They sit in the stores, so the MCP tools, the Token-door routes and
the admin's alike call it; a flow the admin moves to another library retains both workspaces. The
write is done by then, so a `retained` that raises is logged at WARNING by type, and the expiry
follows at the record's next write.

The temp store's `TempStore.retained`, also set to `store.retain`, is called for a workspace's
scope on an add, a delete, a move (for the workspace it left) and every use (SEC-80, SEC-81), and
never for `global`. A workspace that holds temp secrets and nothing that keeps it for ever lasts
`workspace.ttl` or until its last temp secret expires, whichever is longer, then falls back to
`workspace.ttl` with no sweep. The lifetime of a workspace with a config, saved flows or kept
files never asks the `temp_secrets` keeper, since `Keepers.lifetime` stops at the first keep with
no `until`. During a Redis outage the `temp_secrets` keeper
raises, so a record written by a retain that meets the outage keeps for ever (WS-93), and the next `retain` after the outage
gives it its expiry again.

**WS-95.** A workspace's last use is `used_at` on its record, in epoch seconds, absent before any
and read as WS-11 reads a time. `Workspace.visited` stamps it, and every call on a session writes
`visited` (`Workspaces._visit`), with a page or without: the caller's `end_browser` and an open
replacing a browser included. The admin's open of a dormant workspace stamps it too (WS-97). Nothing
else does: not a keep-alive ping, which slides the workspace's expiry and its head's (WS-87) and
stamps `pinged_at` (WS-70) but no use; not the admin's End or End all, which write no workspace
record (WS-9); not the admin's clears, a config save, a list or a header. `Workspace.used` answers
the last use: `used_at`, or for a record without it, the later of its newest history entry and its
head's `opened_at` and `called_at`, never its `pinged_at`, else 0.

**WS-96.** A workspace is in one of three states, judged when the admin list is built
(UI-33), by `Workspaces.clock`:

- **active:** it has a live record and nothing keeps it; or it is kept, has a live record, and its
  last use (WS-95) is within `workspace.ttl`;
- **dormant:** it is kept and not active, a kept workspace with no record included (never used, or
  a memory store after a restart);
- **gone:** it has no live record and nothing keeps it. It is not listed, and WS-98 buries it.

Each row of the list carries `state`, `"active"` or `"dormant"`; `last_used`, the last use in whole
epoch seconds, null with no record or no use; and `kept_by`, each keep as `{kind, count, until}`,
empty when nothing keeps it. `kept` still says the workspace has a config (UI-74). The rows are
sorted by `last_used`, newest first, then the rows with none by key. The kept workspaces with no
record come from one walk of `WorkspaceLayout.workspaces()` per build, which lists only the folders
whose name `valid_name` returns unchanged, so trash (WS-98) and a folder made by hand are never
rows. Each name there with no live record is asked of the keepers, and one nothing keeps is not a
row. The build hands no name to `Workspaces.bury`: the list GET does, before it builds (WS-98).
`global` is never listed.

**WS-97.** `POST /admin/workspaces/{key}/open` (`admin_open_workspace`), behind the Admin door,
makes a workspace active. It first hands its own name, and no other, to `Workspaces.bury` (WS-98).
`Workspaces.wake` answers an active workspace's record unchanged and writes nothing. A dormant one's
record it writes through `change_shared` with `used_at` set to now, making the record when there is
none and a keeper keeps it; a new record takes its lifetime from WS-94. The route answers the
workspace's row as the list has it (WS-96), and marks the list changed (UI-34).

- `global` is refused with a 400, `the shared library is not a workspace: there is nothing to
  open`.
- A name `valid_name` would change, such as one with a surrounding space, is refused with a 400
  (`InvalidName`) before any keeper is asked.
- A workspace with no record and no keeper is a 404, `no workspace called {key}: it has no record
  and nothing keeps it`, as is one whose row cannot be read back from the store.

**WS-98.** A gone workspace (WS-96) leaves no folder and no record. `Workspaces.bury` runs on the
admin list's GET (`GET /admin/workspaces`, a page load), for each folder's name before the list is
answered; on the admin's open, for its own name (WS-97); and in an open (`Workspaces._seat`) when
the workspace has no record, before the record is made, so a new workspace never shows a gone one's
files. It never runs on the broadcast's rebuilds, a header, in a loop (WS-57) or inside a store
write. It deletes nothing for `global`, with no `data.dir`, for a name `valid_name` would not return
unchanged, for a live record or for any keeper. Otherwise `WorkspaceLayout.bury_folder`, in order:

1. ends at a folder that is absent, and never follows or deletes one that is a link;
2. **the guard:** ends at a folder that, or anything in which, was modified within
   `workspace.ttl`. It reads modification times with `lstat` and follows no link, so a read does
   not count. A folder that cannot be read stays too, logged at WARNING by type; one gone, another
   burial having renamed it, ends it silently. The guard spares
   a folder touched within `workspace.ttl`, whatever a record cannot show: a recording still owed
   (`recordings/.pending/`), a first use under way, a memory store's workspace after a restart when
   its folder was touched;
3. checks the folder is still there, ending silently when another burial won while the guard
   walked, then asks again for a keeper and, last, a live record. With either, the folder stays and
   nothing is forgotten. With neither, it forgets the records left under the name, the workspace's
   and every session's, and their capture (`Workspaces.forget`). The forget runs only after the
   guard and this re-check, just before the rename, since a concurrent first open seats its records
   only after it sees the folder gone or renamed; with no lock per workspace, an open that seats its
   record between the record check and the forget can still lose it;
4. renames the folder to `.gone-<uuid4 hex>` directly under `<data.dir>/workspaces/`, a name no
   listing reads, so nothing is ever seen half deleted. A rename that finds the folder gone, another
   burial having won, ends it silently; one that fails otherwise is logged at WARNING by type, and
   the next list GET tries again;
5. removes every `.gone-*` folder there, trash a crash or a failed removal left included. A removal
   that fails is logged at WARNING by type and waits for the next burial.

A burial is logged at INFO, `workspace {name}: gone, its folder was deleted`. A bury that stops
before the rename forgets nothing, so records left under a name with no folder, or with no
`data.dir`, lapse by their own TTL. So does what else a gone workspace leaves: the scrubber's parked
forms and origins (SEC-36) and the pointer and tab keys (ACT-24, ACT-46). The config and flow-hint
caches are keyed by a revision and never serve a gone workspace again.

## The context in parts

**WS-64.** `workspace://current/{part}` answers one key of `workspace://current` as
`{workspace, <part>: value}`. It is built and scrubbed as the whole is, and it never opens a browser.
A key the context leaves out for this workspace answers null. A part that is not one of the
context's keys is refused with a 400 that lists them. `workspace://current` stays the whole.

## The cause, from the last ping the Grid answered

**WS-70.** The record keeps `pinged_at`, the time of the last keep-alive ping that the
Grid answered for the browser the record holds. The monitor writes it after such a ping and never
before. A ping that failed, or found the session gone, writes nothing. The write moves no
`called_at`.

**WS-71.** The cause (WS-21) is measured from the last activity, the latest of
`called_at`, `opened_at` and `pinged_at`, against `grid_timeout` (else 300 s). Idle for that long or
longer is `reaped`, and sooner is `lost`. A ping the Grid answered is activity to the node, so this is
the clock the node reaps by, and neither `session.keep_alive` nor the process that sent the pings
plays a part.

## Tabs in the context

**WS-76.** `workspace://current` carries `tabs`, the session's tabs as `tab` `list` answers
them (ACT-47), and `workspace://current/tabs` serves it alone (WS-64). It is read live when the
browser is, like `in_frame`. With no live browser it is an empty list. A failure reading it leaves
it as an empty list and never fails the read. Reading it never follows a popup: a tab no call has
seen yet is left out until the next call.

## Control in the context

**WS-91.** `workspace://current` carries `control`, and `workspace://current/control`
serves it alone (WS-64): `{"holder": "agent"}`, or `{"holder": "person", "state", "who", "since"}`
while a person has asked for or holds the browser (LIVE-46). It holds no hand-back summary, which
the next result's notice says (LIVE-27). It is read live and never opens a browser; with no live
browser it is `{"holder": "agent"}`.

**WS-92.** `session://{name}/{part}` answers one key of `session://{name}` as
`workspace://current/{part}` does (WS-64), so `session://<name>/control` reads a named session's
control. A name with no session is not found, and a part that is not one of its keys is refused with
a 400 that lists them. Reading makes no record (WS-73). The `control` part also takes `?wait=`
(LIVE-44): `session://{name}/control{?wait}`, as `workspace://current/control{?wait}` does. Both
are served by a resource library (SURF-49).


[redis]: https://github.com/kubed-io/quick-mcp/wiki/redis
[store]: https://github.com/kubed-io/quick-mcp/wiki/store