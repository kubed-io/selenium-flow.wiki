# A replaced browser says so, and a browser in use is kept alive

> **History.** Shipped, and held by [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md):
> the notice (rulings 1, 2, 10, 14 to 17, 23, 24; WS-21 to WS-25) and the keep-alive (rulings 3 to
> 6, 11, 18 to 22, 25, 26; WS-35 to WS-38), with capture's deadline unchanged (ruling 9, WS-33).
> The setting (rulings 12, 13) is also in [config.md](../specs/config.md). One difference:
> `Grid.ping` sends again once on a pooled connection the Grid had dropped, where ruling 21 said
> once (WS-41).

**Status: SETTLED 2026-11-14, issue #133.
Rulings 1–11 are Dr K's, from the issue thread of 11-14; he approved the spec
with them. Rulings 12–27 are the agent's, written when the design was checked
against the code on #146. Dr K confirms them by approving the plan,
`docs/superpowers/plans/2026-11-14-reopen-notice-keep-alive.md`.**
This spec overrides three rules AGENTS.md has carried since the session monitor
(spec 2026-10-09-session-monitor): "The Grid reaps; we let it", "Do not add a
scheduler" and "Nothing that watches sends the Grid a session command". It also
supersedes `2026-09-30-site-data-design.md:230`, which promised that a reopen
says nothing unless site data came back. Earlier specs are history and are not
edited.

## Brief

On 2026-11-13 an agent doing long design work drove one workspace's browser,
then spent five to six minutes in another MCP server (Penpot's) between
selenium-flow calls. Each time, the Grid node's idle timeout
(`SE_NODE_SESSION_TIMEOUT=300`) reaped the browser, and the next call reopened
it in `Workspaces.resolved`, at the same URL, with the same settings, and still
signed in. That happened four times in twenty minutes (the pod log has reopens
at 17:49:27, 17:54:57, 18:00:27 and 18:05:58 UTC, each 325–327 s after the last
gateway call).

The caller was told nothing beyond `site_data: {"restored": [...]}`, and only
because the workspace had saved site data. A workspace without any is told
nothing at all. The page's own state was lost every time: an in-page plugin's
connection and storage. Once, an edit the page had reported as saved seconds
earlier was gone after the reopen.

Two faults, fixed in this order:

1. **No notice.** The only word a reopen leaves is the site-data report, and it
   is held only when it is non-empty (`workspaces.py:1309`). The skill even
   promises the silence (`WORKSPACES.md:119-122`, "invisible except in the
   server log").
2. **Nothing keeps a browser in use alive.** By written rule, nothing sends the
   Grid a session command, so any gap over 300 s loses the browser.

## Research that shaped it

Checked against the code on 2026-11-14.

- **The reopen** is `Workspaces.resolved` (`workspace/workspaces.py:552-643`).
  It logs at 574, announces `session.ended` with cause `lost` at 575, and hands
  `report=opened.get("site_data")` to `remember` at 618. `remember`
  (`:1245-1338`) holds `reopened={"browser", "report"}` only when the report is
  non-empty (`:1309`). `_touch` (`:1367-1397`) hands the held report to the
  first result from that browser, and `settle` (`:940-1004`) puts it on the
  result as `site_data`. `_hold_again` (`:1006-1015`) puts it back when `settle`
  fails afterwards.
- **Every reap reaches that path.** Only `end_browser` and the admin's End
  detach a record, so a reaped browser is always found by `resolved`.
- **Three hosts call `resolved`**, and each one settles its own result:
  `Workspaces.act` (`:776-824`, both surfaces), the bound write
  (`secrets.perform_write`, `secrets.py:762-800`) and a flow run
  (`flows/api.run_for`, `:684-806`). A call that fails raises before `settle`
  and leaves the report held, so today the likeliest first result after a reap,
  a failure, says nothing. Then the next success says `site_data` with no
  explanation.
- **Two more callers settle without being the agent's call.** A paste
  (`Workspaces.paste`, `:826-859`) is the person's; it is handed the report and
  puts it back (`:855-858`). A run's flush before a save step
  (`run_for.before_save`, `:750-754`) parks the report in `flushed` until the
  run ends (`:804-805`). The hand-back (`handed_back`, `:861-938`) is the agent's
  `await_control` and copies `site_data` from its settle (`:936-937`).
- **The record** (`workspace/store.py:99-156`) has no last-call time.
  `history[].at` exists only for recorded pages, and `opened_at` is set at bind.
  `ended`'s comment says "a reap writes nothing, because nothing watches a plain
  session". `from_json` (`:185-220`) reads `reopened` as any dict.
- **What a failed call can say.** `faults.message` (`faults.py:225-255`) is the
  one line both surfaces answer with (`http/answer.py`, `mcp/failures.py`). It
  passes on exactly one note: the one starting `PAGE_NOTE`, which
  `Calls.end` adds (`workspace/calls.py:191-192`).
- **What declares it.** `SITE_DATA_HINT` (`core/capabilities.py:87-128`) is in
  every `_page` response (`:211-221`), in `AWAIT_RESPONSE` (`:426`), and in the
  flow run's `FlowRun` (`spec/schemas.py:468-469`). An MCP screenshot keeps
  beside its image what `_BESIDE_THE_IMAGE` derives from the screenshot's
  response (`mcp/tools.py:266-284`).
- **The monitor** (`monitor/monitor.py`) watches a session only for a reason
  owed on it: `recording`, `capture` or `control`. Its one task looks every
  `LISTING_TICK` (30 s) with one `GET /status`, which is not activity, and
  declares a session `gone` after two listings miss it. `Watch.touched` is moved
  by `calling` and `called` (every call, from `Calls.begin`/`end`), by `touch`
  (live-view presence, `http/admin/live.py:296-298`) and by an attach. It moves
  only for watched sessions. A capture connection closes at
  `touched + timeout` (`:157-159`).
- **The cheapest activity** is `Grid.is_alive`'s `GET /session/{id}/url`
  (`core/browser.py:330-358`). It reads only "invalid session id" as gone, and
  it waits up to `GRID_TIMEOUT` (30 s), retried once. A BiDi or WebSocket ping
  is measured **not** to be activity (session monitor spec, line 55), so the
  keep-alive has to be a WebDriver command.
- **The live view.** A held VNC tunnel already keeps a browser alive through
  the hub (AGENTS.md: 40+ minutes measured; live view ruling 14).
- **Config.** `SessionSettings` (`config.py:180-231`) feeds open defaults only
  through the explicit `FROM_CONFIG` list (`workspace/settings.py:159`), so a new
  leaf there reaches nothing else. Every leaf's description is one sentence of at
  most 100 characters (`test_every_leaf_has_a_one_sentence_description`).
  `docs/notes/Configuration.notes.md` is folded under the generated page.
- **Live, read 2026-11-13/14:** `selenium-flow` runs `:main` with 1 replica. The
  Chrome node has `SE_NODE_SESSION_TIMEOUT=300` and `SE_NODE_MAX_SESSIONS=1`, and
  its HPA (KEDA) scales from 1 to 6. So each browser kept alive holds one node
  pod.

## Rulings

### Dr K's

1. **The notice ships, whether or not the keep-alive does** (11-14). It comes
   first, because it stands on its own.
2. **Any result from a call that reopened the browser says so, plainly and
   once** (11-14): that the browser was replaced, why (`reaped` or `lost`), and
   that page state, unsaved work and in-page connections did not survive. This
   holds whether or not site data came back.
3. **Keep a workspace's browser alive for a configured window after its last
   call, then let the Grid reap it** (option (a), 11-14). The window is a
   setting: **15 minutes** by default, **capped at 60**. Past the window the
   browser is left alone, so an abandoned one still frees its pod.
4. **Every ~4 minutes, one cheap WebDriver command the Grid counts as
   activity,** such as reading the current URL. Nothing else: no page
   interaction, no script (11-14).
5. **A person holding the live view or Control counts as activity** (11-14). A
   held VNC tunnel already counts with the Grid, so this is for clarity, not to
   fill a gap, and the docs say so.
6. **One loop for all workspaces**, not a task per browser. It stops touching a
   browser the moment that browser ends or is reaped (11-14).
7. **The setting's description says the cost** (11-14): each browser kept alive
   holds one Grid pod. With one session per pod and KEDA's maximum of 6, others
   can be blocked.
8. **AGENTS.md is rewritten** (11-14). This deliberately overrides "The Grid
   reaps; we let it", "Do not add a scheduler" and "Nothing that watches sends
   the Grid a session command". Each is rewritten to the new rule and its
   reason: the edit lost on 2026-11-13.
9. **Capture during the window keeps today's behaviour** (11-14). Capture lets
   go at the last call + the node's timeout, and the next call holds it again
   (`Calls._resume`), with Chrome's replay. Holding a capture connection through
   15 idle minutes costs a connection and buys nothing. The docs say capture
   does not follow the keep-alive.
10. **`called_at`, written by `touch`** (11-14). Gone inside the window is
    `lost`; outside it, `reaped`.
11. **The cadence comes from each node's own `grid_timeout`** (11-14): a
    fraction of it with a margin, never more often than every 60 s, and 4
    minutes when a node does not report one.

### The agent's

12. **The setting is `session.keep_alive`**: `SESSION_KEEP_ALIVE`,
    `--session-keep-alive`, in seconds like every other duration here. Its
    default is `900` and its bounds `0..3600`, enforced by the schema, so a value
    over 3600 stops the boot. **`0` turns the keep-alive off**, which is today's
    behaviour. The `session` section's description becomes "How a session opens
    a browser, and how long it is kept alive."
13. **The description holds the cost; the notes hold the rest.** A leaf's
    description is at most 100 characters, so it reads: "Seconds a browser is
    kept alive after its last call, 0 for off; each holds a Grid slot." The fuller
    cost, the capture caveat (ruling 9), presence (ruling 5) and the short-timeout
    limit (ruling 25) go into `docs/notes/Configuration.notes.md`, folded under
    the generated row. This is how ruling 9's "in the setting's description" is
    met.
14. **The window a reopen is judged by** is the longer of `keep_alive` and the
    node's timeout (`record.grid_timeout`, else the monitor's `DEFAULT_TIMEOUT`,
    300). The Grid cannot reap sooner than its own timeout even with the
    keep-alive off or shorter. The last call is `max(called_at, opened_at)`,
    since an open is activity, and so a record from before `called_at` existed
    is judged from its open. A browser gone at or past that window is `reaped`.
    Sooner, it is `lost`: a node gone, a KEDA scale-down, a Grid redeploy, a
    crash.
15. **A failed call is a call.** It stamps `called_at` too, and it takes a held
    notice onto its error, once (ruling 2: the first result after a reap is
    often an error). The monitor's window already counts failed calls
    (`calling`/`called`), so the two clocks agree.
16. **What the notice looks like.** On a result it is
    `"reopened": {"cause": "reaped" | "lost", "message": <sentence>}`, with
    `site_data` beside it when a report came back. On an error it is one
    sentence (`faults.REOPEN_NOTE`), which `faults.message` says before the page
    note. When saved site data came back, the sentence ends "Saved site data was
    put back for N site(s)." An error cannot carry the report's structure, and
    leaving it held would bring `site_data` back later with no explanation. The
    sentences are fixed copy in `faults.py` (see *Design*).
17. **The bus keeps its word.** `session.ended`'s cause for a reopen stays
    `lost` (session monitor spec, line 304: a call found it gone before the
    monitor did). The notice's `lost` is a separate word, about the window. The
    reopen's log line names the notice's cause.
18. **`keepalive` is a monitor reason with no events and no sink.** It never
    opens a BiDi connection. It is owed at every open and reopen
    (`Monitor.opened`), and at the start of every call (`Calls.begin`). The second
    is there because watches are process memory: after a restart, a session
    opened before it would otherwise never be kept.
19. **The watch outlives the window.** Past the window it sends nothing and
    goes on listing, until the Grid's listing says the session is gone or it
    ends. A call after the window but before the reap moves `touched`, and the
    pings start again. Releasing the reason at the window's end would leave that
    browser unkept, because a touch reaches only watched sessions.
20. **The ping is never a touch, and never runs under a call.** It does not
    move `touched`, so it extends neither the window nor capture's deadline. It
    is skipped while a call on the session is in flight: the call is activity,
    and a ping queued behind a long script would hold a worker thread for
    nothing.
21. **`Grid.ping(session_id)`** is `is_alive`'s request and reading, sent once
    with `SHOWN_TIMEOUT` (5 s), because nobody waits on it. A ping that answers
    "invalid session id" stops that watch's pings. Only the listing announces
    `gone`: `/status` is the truth about liveness (AGENTS.md).
22. **Every open session is watched now, so every one gets the listing's
    `gone`.** `session.ended(gone)` reaches the collector (ignored unless owed),
    the tunnels (they close their viewers) and Control (it releases), as it
    already does for watched sessions. `Monitor.ended` announces once, so the
    later `lost` from `resolved` is not said again.
23. **A paste and a run's flush before a save leave the notice held**
    (`settle(deliver=False)`). The paste is the person's, not the agent's. The
    run says it at its end, or on its error. This replaces the paste's
    `_hold_again` and the run's `flushed` copy.
24. **A pending `await_control` needs no rule of its own** (the issue's open
    question). It waits only while a person holds Control, and their tab's
    heartbeat is presence (ruling 5).
25. **The interval is `max(60, min(0.8 × t, t − 60))`** for a node timeout `t`,
    and 240 s when the node does not say. That gives 240 s for 300, 480 s for
    600 and 60 s for 120. The loop wakes when a ping is due, rather than on the
    next 30 s tick. A node timeout of 60 s or less cannot be held reliably under
    the 60 s floor, and the notes say so.
26. **One ping at a time, in the loop's look**, each bounded by 5 s. With at
    most six browsers on this Grid, that is at worst 30 s, inside one tick.
27. **No new integration flow.** Nothing a person would see break escapes the
    unit tests on the monitor's clock (AGENTS.md, less is more).

## Design

### The notice

**The record** (`workspace/store.py`):

- `Workspace.called_at: float = 0.0` is when this workspace's last call ended,
  in wall time. `from_json` reads it with a helper that keeps only a finite
  non-negative number that is not a bool, and gives `0.0` for anything else, so
  a malformed value never costs the record.
- `Workspace.reopened` holds `{"browser": id, "cause": "reaped" | "lost",
  "report": {...} | None}`, or `{}`. It is held for **every** silent reopen.
- `Workspace.notice` (a property) is the notice held for the browser this record
  holds, `{"cause", "report"}`, or None. A held dict without a valid `cause`, one
  written before this change, reads as `reaped`.
- The `ended` comment loses "because nothing watches a plain session". A reap
  still writes nothing to the record.

**The words** (`faults.py`, beside `PAGE_NOTE`), as fixed copy:

```python
REOPEN_NOTE = "The browser was replaced before this call: "
REOPENED = {
    "reaped": REOPEN_NOTE + (
        "the old one sat idle too long and the Grid ended it, so a new one was "
        "opened at the same page with the same settings. Anything that lived "
        "only in the old page is gone: unsaved work, page state and the page's "
        "own connections. Check the page before you go on."
    ),
    "lost": REOPEN_NOTE + (
        "the old one ended while this workspace was in use (its Grid node may "
        "have stopped or restarted), so a new one was opened at the same page "
        "with the same settings. Anything that lived only in the old page is "
        "gone: unsaved work, page state and the page's own connections. Check "
        "the page before you go on."
    ),
}
```

`reopen_note(cause, restored)` is `REOPENED[cause]`, plus " Saved site data
was put back for {restored} site(s)." when `restored` is non-zero.
`message(exc)` says the error's line, then any note starting `REOPEN_NOTE`, then
any note starting `PAGE_NOTE`. No other note is said.

**The reopen** (`Workspaces.resolved`):

- `Workspaces(keep_alive: int = 0)` is the window, in seconds, from
  `session.keep_alive`.
- `resolved` judges the cause before it reopens: `_cause(record, now)` by ruling
  14. It logs `the browser is gone from the grid (%s), reopening for workspace
  %s` with the cause, and the bus still hears `lost` (ruling 17).
- `remember(..., reopened: dict | None = None)` replaces `report=`. It holds
  `{"browser": session_id, **reopened}` when given and `{}` otherwise, so any
  other bind still drops an earlier notice. `resolved` passes
  `{"cause": cause, "report": opened.get("site_data")}`.

**Saying it on a success** (`_touch`, `settle`):

- `_touch(..., deliver=True)` stamps `called_at` on every write it makes, and
  hands over `r.notice` (then `delivered()`) only when `deliver`. It returns
  `(notice, page)`. `touch` returns the notice.
- `settle(..., deliver=True)` puts `result["reopened"] = {"cause",
  "message": REOPENED[cause]}`, and `result["site_data"]` when the notice has a
  report. On a failure after the touch, `_hold_again(name, notice, browser)`
  puts the whole notice back for the host's `failed` to say.
- A paste and `run_for.before_save` pass `deliver=False` (ruling 23). The
  paste's `_hold_again` call and `run_for`'s `flushed` copy (`:804-805`) go.
- `handed_back` copies `reopened` from its settle, as it copies `site_data`.

**Saying it on a failure** (`Workspaces.failed(name, exc, *, browser)`):

- In one `store.change`: when the record holds `browser`, it stamps `called_at`,
  takes `r.notice` and `delivered()`. When it holds another browser, it only
  stamps `called_at`.
- With a notice, it does `exc.add_note(faults.reopen_note(cause,
  len(report.get("restored") or [])))`.
- It never raises. A store failure is logged by type, and the caller's own error
  is the one to see.
- The three hosts wrap everything after `resolved` in one `try` whose `except`
  calls `failed` and re-raises: `act` (the `_said` and the `settle`),
  `perform_write` (the locked block and the `settle`) and `run_for` (the run
  and its end `settle`).

**Declared** (`core/capabilities.py`): `REOPENED_HINT`, beside `SITE_DATA_HINT`:

```python
REOPENED_HINT = {
    "type": "object",
    "description": (
        "Present only on the first result after this workspace's browser was "
        "replaced by a new one. What lived only in the old page is gone. Said once."
    ),
    "properties": {
        "cause": {
            "type": "string",
            "enum": ["reaped", "lost"],
            "description": (
                "reaped: it sat idle past the keep-alive window and the Grid "
                "ended it. lost: it ended while the workspace was in use."
            ),
        },
        "message": {"type": "string", "description": "The same, as a sentence to act on."},
    },
    "required": ["cause", "message"],
}
```

It goes in `_page` (so `_BESIDE_THE_IMAGE` keeps it beside a screenshot), in
`AWAIT_RESPONSE`, and in `FlowRun` (`spec/schemas.py`). `open_session` never
carries it: an explicit open is not a surprise. `network_body` cannot succeed
after a reopen (the new browser does not hold the body), so its failure says it.

### The keep-alive

**The setting** (`config.py`, `SessionSettings`):

```python
keep_alive: int = Field(
    900, ge=0, le=3600,
    description="Seconds a browser is kept alive after its last call, 0 for off; each holds a Grid slot.",
)
```

**The ping** (`core/browser.py`): `Grid.ping(session_id) -> bool`, by ruling
21. `is_alive` and `ping` share one private reading,
`_alive(session_id, *, timeout, retry)`.

**The monitor** (`monitor/monitor.py`):

- `KEEPALIVE = "keepalive"`. `Monitor(..., ping: Callable[[str], bool] | None =
  None, keep_alive: float = 0)`. Built without them, a monitor keeps nothing
  alive, which is every existing test's monitor.
- `ping_interval(timeout: int | None) -> float` is a module function by ruling
  25, with `PING_FLOOR = 60`, `PING_FALLBACK = 240`, `PING_SHARE = 0.8` and
  `PING_MARGIN = 60`.
- `Monitor.keep(workspace, session_id, *, browser="", grid_timeout=None)` owes
  `KEEPALIVE` when `keep_alive > 0` and `ping` is set, and does nothing
  otherwise. `opened` calls it after publishing. `Calls.begin` calls it before
  `calling`, through `told`.
- `Watch` gains `pinged: float = 0.0` and `ping_gone: bool = False`.
- In each look, after `_keep`, `_pinged(w, now)` runs for a watch owing
  `KEEPALIVE`. It returns at once when the watch's pings are over (`ping_gone`),
  when the window has passed (`now - w.touched >= keep_alive`), when a call is
  in flight (`_in_call`), or when the next ping is not due
  (`now < max(w.touched, w.pinged) + ping_interval(w.timeout)`). Otherwise it
  sets `w.pinged = now` and runs `ping` in a worker thread, as the listing is
  run. False sets `ping_gone`, and an exception is logged by type, with the
  workspace and never the Grid id. Neither one touches.
- `_wait` also wakes for the next ping due inside a window.
- The module docstring's "Every session is announced; only owed ones are
  watched" and "The Grid reaps; this server ends no session on a timer" are
  rewritten to rulings 3, 18 and 19.

**The wiring** (`server.py`): `Monitor(..., ping=self.grid.ping,
keep_alive=settings.session.keep_alive)` and `Workspaces(...,
keep_alive=settings.session.keep_alive)`.

## Where it lands

- **Code:** `workspace/store.py`, `workspace/workspaces.py`, `workspace/calls.py`,
  `faults.py`, `secrets.py`, `flows/api.py`, `core/capabilities.py`,
  `spec/schemas.py`, `monitor/monitor.py`, `core/browser.py`, `config.py`,
  `server.py`.
- **Generated**, regenerated rather than edited: `tests/golden/openapi.json`, the
  wiki's action pages (every `_page` response gains `reopened`) and
  `Configuration.md`.
- **The skill:** `references/WORKSPACES.md` (line 38's `grid_timeout` sentence
  and *The Grid can still take the session away*, 117-130),
  `references/TROUBLESHOOTING.md` (*An invalid or unknown session*, 92-97) and
  `references/CONFIGURATION.md` (*Two lifetimes*, 196-205).
- **The wiki, by hand:** `notes/Configuration.notes.md` (a new section),
  `notes/save_site_data.notes.md:14-15`, `Workspaces.md` (77-81, 123-132),
  `Deployment.md` (236-241) and `Administration.md` (120-124).
- **README.md:118.**
- **AGENTS.md:** the site-data bullet at 597, *Refresh, not cleanup* (652-674),
  the monitor's reasons (688-693), the recordings rule at 731-741, and *Two
  lifetimes* (1311-1323).
- **CHANGELOG `[Unreleased]`**, two lines: one for the notice, one for the
  keep-alive.

## Tests (for the plan)

- **The notice:** a reap with no site data says `reopened` once, and the next
  result does not. A reap with site data says both. The cause is tested on each
  side of the window, with the keep-alive on, off and shorter than the node's
  timeout. An old held `{browser, report}` reads as `reaped`. `called_at` is
  read tolerantly. A paste and a save step leave the notice held. A hand-back
  carries it.
- **On a failure:** the first call fails and its error carries the sentence (and
  the site-data count), and the next success says nothing. The same holds for a
  bound write and a flow run that fails to start. `faults.message` orders the
  notes.
- **Declared:** every response that declares `site_data`, except
  `open_session`'s, declares `reopened`. So does `FlowRun`.
  `_BESIDE_THE_IMAGE` keeps it.
- **The keep-alive, on the monitor's clock:** a ping inside the window and none
  after it. A call's touch and presence's touch each extend the window. No ping
  after `ended`. A ping answering gone stops the pings. No ping while a call is
  in flight. A ping never moves `touched`. The interval for 300, 600, 120 and
  None. One wake per due ping. `opened` and `Calls.begin` owe the reason, and a
  monitor without `ping` owes nothing.
- **Config:** the bounds, the default and the wiring.
- **No integration flow** (ruling 27).

## After deploy

A person checks, from the pod log and the Grid:

- no reopen line after a gap of more than 300 s and less than 15 minutes;
- a reopen line saying `(reaped)` after more than 15 minutes idle;
- the Chrome node replicas falling back once the window and the node's timeout
  have both passed (at most about 20 minutes after a workspace's last call).

Nothing in the cluster repo has to change: the default applies.
`SESSION_KEEP_ALIVE` is there for an operator who wants a different window.

## Out of scope

- Saying the window to the agent in `workspace://current`. `grid_timeout` stays
  what it is.
- A keep-alive for a session whose watch was lost in a restart and that is never
  called again. It is reaped as today.
- Why the lost edit of 2026-11-13 was lost (the page's own storage, unverified).
  The question is moot once both fixes land.
