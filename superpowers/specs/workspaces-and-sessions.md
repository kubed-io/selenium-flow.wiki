# Workspaces and sessions

A caller names a workspace, and the server hands it the browser that name holds. The workspace
lasts: a record, a flow library and files, under one name. A session is a live browser open in it,
held on the Grid: every workspace has its default session and may have sub-sessions beside it
(WS-47); *(proposed)* a workspace holds an ordered list of sessions, the first of them main (WS-81).
Its settings are in [session-settings.md](session-settings.md), and the headers that carry them in
[surfaces.md](surfaces.md).

## Use cases

- An agent names `?workspace=research-bot` in its MCP URL, calls `open_session`, and after a
  reconnect or a week gets the same browser back at the same page.
- An agent is away ten minutes and its browser waits. Away an hour, the next call reopens one
  where it was, and its result says the old one was replaced and why.
- An operator ends a browser from the admin UI, and the caller's next `open_session()` carries on.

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
handshake still answer. A call that may run as a task is refused at submission (WS-5).

**WS-3.** A name matches `names.NAME`: letters, digits, dots, dashes and underscores, starting
with a letter or digit, 64 characters at most. Case is kept, so `Desk` and `desk` are two
workspaces. `stdio` and `global` are refused to a caller (`RESERVED_WORKSPACES`). A name is never
rewritten.

**WS-4.** An unnamed request is refused with `UNNAMED`, a 400, by anything that needs a
workspace. The flow library is the exception: an unnamed caller reads the shared `global` library,
which nobody may write (`Caller.library`). `X-Session-Key` names nothing: alone it leaves the
request unnamed, and beside a name it is ignored. `?session=` names no workspace: alone it leaves the
request unnamed, and beside a name it pins a session (WS-49). A retired `X-` setting header is
refused in place of the name (SURF-10).

**WS-5.** A background task's worker is named and pinned only by the private headers `Carry` wrote
at submission. See PROT-17 and PROT-18.

**WS-6.** No MCP tool or `/browser` endpoint takes or returns a Grid session id. The open's result
drops it, with what was sent and what ran (`OPEN_PRIVATE`). The admin API may show it.

**WS-55.** Nothing on the MCP surface lists workspaces. No tool or resource returns more than
the caller's own, and `workspace://current` is that shape. The admin's view of every workspace is
HTTP routes and the UI, never a tool or a resource: there is no `grid://sessions` resource and no
`browser_sessions` tool.

**WS-56.** A workspace name is an address, not a credential. A caller holding the token, or a valid
JWT, who knows a name drives that workspace's browser. Sharing a browser is by name only.

## The record and its store

**WS-7.** The store maps a name to one record (`workspace.store.Workspace`), never a browser.
A record holds `session_id` ("" when no session is open), `opened_at`, `settings`, `set_by`,
`history`, `site_data`, `reopened`, `called_at`, `opened_by`, `grid_timeout`, `window_seen`,
`sent`, `ran` and `ended`. Its page, `url`, is the default session's top entry in `history`
([site-data.md](site-data.md)).

**WS-8.** The backend is `memory` or `redis` (`workspace.store`). Redis asked for and unreachable,
or its package missing, stops the boot (`StoreUnavailable`); it never falls back to memory.

**WS-9.** Every write sets the record's expiry to now plus `workspace.ttl` (default 86400 s), except a
kept workspace's (WS-63).
A read never moves it. Memory treats a lapsed entry as absent and purges lapsed entries whenever
`records()` runs, and Redis expires them with `EX`. Nothing deletes a workspace: one that is not kept expires, and
the next call that names it starts a new record.

**WS-10.** Every write is a compare-and-set against the record as it is at write time. Redis
retries under `WATCH` up to ten times, then raises `StoreConflict`. A Redis key is `redis.prefix`
(default `selenium-flow:workspace:`) plus the name. `records()` scans the prefix, reads with one
`MGET` and skips the `pointer:` keys.

**WS-11.** A stored record is read tolerantly (`Workspace.from_json`):

- anything but a JSON object is a miss;
- a field of the wrong type reads as empty: `grid_timeout` is read only as a positive int and
  `called_at` and `opened_at` only as a finite non-negative number that is not a bool;
- a record whose `set_by` does not name a known source for exactly its settings' keys keeps no
  settings and no `session_id`.

## Opening a session

**WS-12.** `open_session` (`POST /browser`) is the only place a browser is created. A call needing a
browser in a workspace with no session open raises `faults.NoSession`, a 400 telling the caller to
call `open_session`. A detached record reads the same as none.

**WS-13.** An open runs in this order:

1. It is refused with `faults.Controlled` (409) while a person holds the held browser
   ([live-view-and-control.md](live-view-and-control.md)).
2. Settings are resolved and checked ([session-settings.md](session-settings.md)).
3. An explicit `url` is checked by `allowed_navigation`.
4. The browser this session holds is ended (WS-18); no other session's is (WS-51).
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
(`DELETE /browser`), the admin's End (`DELETE /admin/workspaces/{key}/session`) and an open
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
its own result or error. `await_control`'s hand-back carries `reopened`. `open_session` never
carries it, and an explicit open drops a held notice (WS-14).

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
poll while a request waits.

## One call at a time

**WS-39.** A call that drives a browser holds that browser's turn (`locks.driving`, keyed by
Grid id) from before `Calls.begin` to after its result is scrubbed, and a second call on it waits,
with no timeout of its own. The holders are `act`, the bound write, each flow step, a paste and
`await_control`'s read. `Recipe.run` takes the turn again in the same thread. The turn is
reentrant and fair (each wait takes a ticket), lives only while held, waited for or under a flow
run, and is process-local.

**WS-40.** `open_session`, `end_browser` and reads of the record take no turn. `end_browser` sets
the hold's ending flag: a running `assert` raises `cancel.Ended` at its next poll, a driver failure
under an ending is answered as the ending, and a call queued before the end raises it at its turn
without touching the browser. `Ended` is a 404. `locks.behind` marks a queue without holding a
thread ([live-view-and-control.md](live-view-and-control.md)).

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
`tabs` (WS-76), `grid_timeout`, `version`, `store`, `settings`, `tags` (FLOW-57), `guidance`
(PLG-60) and `config` (WS-66), and `flows_here`, `captured`, `site_data` and `config_url` when they
apply, and
`session`, `default` and `sessions` (WS-72). Its parts are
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
browser that took it", never answered empty.

**WS-45.** A moved URI is refused with its new spelling by `names.retired_uri`, in `show`,
`read_resource`, `keep_file` and `upload_file`, and when the URI is read directly (`session://console`,
for one), so a saved flow names its own fix; saved flows are
never rewritten. `names.MOVED` is tried in order, and the first prefix matching the URI, or the URI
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

> *(proposed)* [Sessions as a list](#sessions-as-a-list-proposed) overtakes this section once it is
> built: WS-47, WS-48, WS-50, WS-53, WS-60, WS-72 and WS-77 whole, WS-49's steps 3 and 4, and the
> session half of WS-56. WS-7's fields move to each session's record and WS-13's step 4 narrows
> to WS-85. Until then this section is what the code does.

The reasoning is in
[the multiplayer design](../plans/2026-11-13-multiplayer-sessions-design.md), rulings 21 to 36.

**WS-47.** A workspace has one default session and may have sub-sessions beside it.
The default session is the workspace's session as it is today: its record is the workspace's record
(WS-7 to WS-9), and a workspace whose only session is the default behaves exactly as before. Every
other session is a sub-session. What a workspace is, how it is named (WS-1 to WS-4) and the
`global` library do not change.

**WS-48.** A session has a name. The default session is always `default`; any other
name, given on a call or pinned, is a sub-session's, so which session is the workspace's never
depends on who opened first. `current`, `downloads`, `console`, `network`, `files` and `site-data` cannot name a
session, and any other name
follows WS-3's rule. `open_session` answers `session`, the name, and `default`, true for the
default session.

**WS-49.** A call reaches, first match wins:
1. the session pinned on its connection, by the `Sf-Session` header or the `?session=` parameter;
   no call on that connection reaches another session;
2. the session its `session` argument names;
3. when its token has a subject and the default session's owner (WS-50) is another subject, that
   subject's sub-session, made by its first call;
4. the default session.

A call whose `session` argument differs from its pinned session is refused with a 400 that names
neither (WS-79). So is a `keep_file` whose `session://{name}/downloads/{file}` address names one
session and whose `session` argument names another (FILE-25).

**WS-50.** The default session's owner is the first token subject that reaches it,
kept on its record as `owner` and never rewritten: a later `open_session`, even one naming
`default`, leaves it, and ending the browser keeps it. A record with no owner, because only
callers with no subject have reached it or it was written before sub-sessions, is claimed by the
next subject that reaches it. A new record starts with none, and the first subject to open a new
workspace owns it. A caller with no subject never owns the default and always reaches it. A subject
that is not the owner and cannot name a session (it breaks WS-3's rule, is reserved, or is
`default`) is refused with a 400 asking for a `session` argument or a pin.

A sub-session made for a token's subject (WS-49, 3) is named by the subject and shown by the
token's `preferred_username` as its `label`; the server compares the name. Every other session's
label is its name.

**WS-51.** Each session is its own Grid browser. One placement layer gives a session its
browser, and no tool or route knows how. Opening a sub-session never ends another session: WS-13's
step that ends the held browser applies only to the same session. Several sessions in one browser
are not built.

**WS-52.** Each session has its own cookies, storage, downloads, capture, current frame,
current origin and window, since each has its own browser. A sub-session starts empty: nothing is
seeded from another session.

**WS-53.** Callers that name the same session share it, whatever their token, and their
calls take turns (WS-39). The server does not tell them apart.

**WS-54.** A workspace's files, flows, config and history are the workspace's, shared by every
session. History is written to the workspace's record from every session, through its
compare-and-set, so two sessions writing at once lose no entry, and each entry names the session it
happened in (`session`: `default` or the sub-session's name). A session's page is its own newest
entry, and a save reads only its own session's sites (SITE-11).

**WS-59.** A session's record holds its settings and saved site data; its last page is its
newest entry in the workspace's history (WS-54). None of it is written to `workspace.yaml`. Settings are each session's own: a sub-session opens from
the server's config, the headers and its call, never from another session's settings.
`save_site_data` saves into the calling session's record, and a session reopened after a reap
restores its own (SITE-37).

**WS-60.** The default session's record lasts as WS-9 and WS-63 say. A sub-session's
record lasts `session.sub_ttl` (default 3600 s) after its last use, in a kept workspace too. After
that the sub-session is gone: a call that names it is refused as a session never opened is
(`faults.NoSession`), and `open_session` starts it afresh.

**WS-72.** `workspace://current` carries `session`, the caller's session as WS-49
resolves it, `default`, and `sessions`: each session's `name`, `label`, `default`, `live` and
`url`, and its `uri`, `session://<name>`, the default first. `open_session`'s result carries `others`, the same entries for every
session but the caller's. Only the caller's own entry has its whole `url`; every other session's is
its origin, path and hash route, without the query or fragment, which can carry OAuth codes and
reset tokens and may be another token subject's (WS-49, 3).

**WS-73.** A session's data is read by its name: `session://{name}` is its context;
`session://{name}/console`, `/network` and `/network/{id}` its capture; `/site-data` and
`/site-data/{site}` its saved site data; `/downloads` and `/downloads/{file}` its downloads. Each
answers as its caller's-own twin does: `workspace://current`, `workspace://console`,
`workspace://network`, `workspace://network/{id}`, `workspace://site-data`,
`workspace://site-data/{site}`, `session://downloads` and `session://downloads/{file}`, which
answer for the caller's own session as a call that names none reaches it (WS-49). A name with no
session is not found. Reading, by either form, makes no record and claims no default (WS-50).

**WS-79.** A URI a result hands back reads the session the call acted in. It is the
`workspace://` or `session://downloads` form when that session is the caller's own (WS-73), so a
call that names no session, and every call on a pinned connection, hands back what it always has;
otherwise it is the `session://<name>/…` form, `default` included. This holds for a call's
`page.see` (CAP-53), `save_site_data`'s and a restore report's `uri` (SITE-16), `network_body`'s
`uri`, a downloads listing's `uri` and its entries' `uri` and `keep_with` (FILE-25), `keep_file`'s
`from`, and the `site_data` of a session's context. An error's text never names a sub-session
(WS-49, 3), since error texts are logged: where one points at a session's data, it gives the
`workspace://` form and the `session://{name}/…` form with `{name}` written as is.

**WS-80.** A blank `session` argument counts as not given, as every blank optional argument does
(SURF-25): the call reaches what WS-49 reaches without it.

**WS-74.** `end_browser` ends the caller's session's browser and keeps its record. The
admin ends any session's browser (`DELETE /admin/workspaces/{key}/session?session=`), or every
session's at once (`POST /admin/workspaces/{key}/end-all`, which answers how many ended). Either
keeps every record, and ending one session leaves the others' browsers open.

**WS-75.** Nothing caps a workspace's sessions. An open that finds no free browser
waits and fails as the Grid says, as any open does today.

**WS-77.** A sub-session's record is kept under `<workspace>/<name>`, beside its
workspace's record, which cannot collide since a name holds no `/` (WS-3). One index on the
workspace's record lists its sub-sessions, and whatever lists workspaces (the admin, the monitor's
owner lookup, the live tunnels) reads workspaces only. Forgetting a workspace forgets its
sub-sessions.

**WS-78.** Only `open_session` opens a browser, for any session. A call that names a
session with no browser, or a sub-session with no record, is refused with `faults.NoSession`,
saying `open_session` opens it, so a mistyped name never starts a browser. A token subject's
sub-session (WS-49, 3) gets its record at that subject's first call, and its browser from that
subject's `open_session`.

## Sessions as a list *(proposed)*

The reasoning is in [the sessions-list design](../plans/2026-11-27-sessions-list-design.md). Main
is a place in a list, never a kind of session: every session works the same way.

**WS-81.** *(proposed)* A workspace holds an ordered list of sessions, empty until the first
`open_session`. Every session is stored the same way, as its own record at `<workspace>/<name>`;
the workspace's record keeps the list (`sessions`, the names in order), its history and nothing of
a browser's. The session at the head of the list is the **main** session. Main is a label: no call
is ever sent to a session because it is main, and a session alone in its workspace is main
whatever its name. Every other session is a sub-session only because another heads the list.

**WS-82.** *(proposed)* A session's name is, first match wins: the session pinned on the
connection (`Sf-Session`, `?session=`), the call's `session` argument, and the caller's own name.
The caller's own name is its token's `preferred_username` when that is a valid name (WS-3), else
its subject. The server token is the subject `admin`, named `admin`. A server with auth off, and
stdio, are one subject named `default`, because nothing names it. `default` means only that; it
says nothing about a session's place in the list.

**WS-83.** *(proposed)* A call that names no session acts in its caller's own session, the one
WS-82 names for it. Two callers with different subjects that name nothing each reach their own,
and whichever opened first is main.

**WS-84.** *(proposed)* A session is held by the subject that opened it, kept on its record as
`holder`. A call from another subject that names it, by argument or pin, is refused with a 403 that
names neither subject, and nothing is opened or made. Callers with the same subject share the
session and take turns (WS-39), whatever their connection. The server token and the no-auth
subject follow the same rule as an OIDC subject. The admin UI's routes (view, live, End, End all)
are the admin's and are not bound by it.

**WS-85.** *(proposed)* `open_session` adds the session it names to the end of the list when the
list does not hold it. On a session whose browser is live, held by the caller's subject, it joins:
it answers that session as it is, with `joined: true`, and ends no browser, unless the call
changes the browser or an option, or passes `fresh`, which replace the browser as WS-13 says.

**WS-86.** *(proposed)* When `open_session` opens a browser in a session and the session at the
head of the list is idle (it has no live browser), the opening session moves to the head and
becomes main; the old head stays in the list behind it. A head with a live browser is never moved.
Nothing else reorders the list. The workspace keeps the move as `main_moved`, `{from, to, at}`,
and the first result of a call acting in `from` after the move carries it once, beside
`main: false`.

**WS-87.** *(proposed)* A session's record lasts by its place in the list. The head lasts as the
workspace does: `workspace.ttl` after its last use, or for ever in a kept workspace (WS-9, WS-63).
Every other session lasts `session.sub_ttl` after its own last use, and leaves the list when it
expires. A session that moves takes the lifetime of its new place. Every session's call writes the
workspace's history, which slides the workspace's expiry, so the head never expires while any
session is in use.

**WS-88.** *(proposed)* Every session has `last_used`, the latest of its `opened_at`, `called_at`
and `pinged_at` (WS-70). A session is **active** while its browser is live and **idle** otherwise.

**WS-89.** *(proposed)* `open_session` answers `session`, `main` and `others`, each other session
as `{session, main, live, last_used, url}`. `workspace://current` carries `session` (the caller's
own, WS-83), `main`, and `sessions` in list order, each `{name, main, live, last_used, url, uri,
yours}`, `yours` saying whether the caller's subject holds it. Another holder's `url` is cut as
WS-72 cuts it. No surface carries `default` or `label` as a key.

**WS-90.** *(proposed)* A stored record that holds session fields inline (the shape before WS-81)
is moved once, at its first read, into `<workspace>/default` at the head of a new list, held by
the record's `owner`, or by the no-auth subject when it has none; `owner` is dropped. A
sub-session's record keeps its place, held by its subject, or by the record's old `owner`.

## A config for each workspace

The reasoning is in [the workspace config design](../plans/2026-11-14-workspace-config-design.md).

**WS-61.** A workspace can have a config: the file `workspace.yaml` in the root of its
folder, `<data.dir>/workspaces/<name>/`. It is a YAML mapping, and a JSON object reads too. Its one
key is `flows`, which holds `global` (WS-67). Any other key, at any level, is refused naming it, so
the file never holds a secret's value: no key takes one. With no `data.dir` there is no folder and no
config, and the admin API's config routes answer 409, `this server keeps no workspace folders:
data.dir is unset`.

**WS-62.** The config is read while the server runs. A read goes through a cache keyed by
the file's revision (inode, size and modification time) that holds the parsed result, valid or not,
so a warm read is one `stat` and an edit on disk is seen at the next read. The server's own config
stays as it was read at start ([config.md](config.md)).

**WS-63.** A workspace whose folder holds `workspace.yaml` is kept: its record is written
with no expiry while the file exists. Saving the file drops the expiry of a record that has one,
and removing the file sets it again (WS-9), both at once, not at the record's next write. The
admin's list of workspaces shows a kept workspace even when it has no record.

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
- `DELETE` removes the file, and the workspace expires again (WS-63).

**WS-66.** `workspace://current` carries `config`, every setting the file may hold as
`{path: {value, source}}`. `source` is `workspace` when the file sets the value and `default`
otherwise, as the Settings tab's rows say where theirs came from (UI-72). It also carries
`config_url`, the admin UI's view of this workspace's config, when the server knows its public URL.

**WS-67.** `flows.global` is a tag filter (FLOW-55) over the `global` library.
- Unset, the workspace is offered every `global` flow.
- Set, a `global` flow the filter does not let through is not offered to the workspace. It is
  missing from the listing, from `flows_here` and from the tags in use (FLOW-56), and reading or
  running it by name answers as for a name in neither library (FLOW-18).
- The workspace's own flows are never filtered, and the admin still sees every `global` flow
  (UI-77).

**WS-68.** A workspace whose `workspace.yaml` does not parse or validate refuses every
MCP call and every Token-door request that names it, `workspace://current` included, except a
read of the embedded skill (`skill://`), which holds no workspace data and says how to guide a
person to the fix (PLG-62). The refusal is
a 409: `this workspace's config is invalid: <reason>. An admin fixes it in the admin UI`, followed
by `config_url` when there is one. The admin UI and API still read, edit and delete the file. The
log names the workspace and the reason once for each revision of the file.

**WS-69.** A config the admin saved applies from the next call that reads it, with
nothing restarted. A call already running finishes under the config it started with.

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
