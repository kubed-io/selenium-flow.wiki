# Live view: watch, and type into, a workspace's browser from the admin UI

**Status: DRAFT 2026-10-27, issue #83.** Written on the issue from the thread
with Dr K. It is for the pull request's agent to check against the code and
then turn into the plan. Rulings 1–19 are settled. Rulings marked *agent's
call* were told to Dr K on the issue, or are first written here. A pull request
reads them, says so, and may argue with them. *Open* lists what is not
settled. Start with rulings 13–16, the per-viewer gate and the audit line,
which arrived last, and with Open 1.

The spec builds on two others: session capabilities
(`2026-10-26-session-capabilities-design.md`), which gave the record
`ran.live_view` and the Session tab, and the session monitor
(`2026-10-09-session-monitor-design.md`). The admin UI is drawn in
project-docs, in `design/live.md` and `design/README.md` (Penpot file *Admin
UI*). This spec says what the UI needs from the server, and where the design
applies. It does not redraw the design.

## Brief

From the admin UI, someone can watch a workspace's live browser and type into
it. The Grid's nodes already run x11vnc and websockify. selenium-flow proxies
the session's VNC stream behind the admin sign-in, answers the VNC password
itself, and draws it with noVNC's JS client in a new **Live** tab. The tab sits
small in place and has a fullscreen option. Watching is on demand. Opening the
tab connects, and leaving it disconnects. A forgotten tab is dropped, because a
held tunnel keeps the browser alive on the Grid for ever.

## Rulings

1. **The Grid's built-in VNC, not a new streamer** (Dr K, 10-25). m1k1o/neko
   (WebRTC) is parked.
2. **selenium-flow is the only door** (Dr K, 10-25). The hub's own
   `/session/*/se/vnc` is blocked at the ingress, on the Grid side.
3. **Nobody signs in to VNC** (Dr K, 10-25). The admin sign-in is the
   credential.
4. **One generated password** (Dr K, 10-25). An ESO `Password` generator
   makes one Secret. The Grid's chart uses it, and selenium-flow mounts it.
5. **On demand, never an `open_session` option** (Dr K, 10-25). Opening again
   ends the browser you wanted to watch.
6. **The admin UI first** (Dr K, 10-25). A live view in `show` waits.
7. **selenium-flow owns the tunnel's life** (Dr K, 10-26). It closes upstream
   in three cases: when the viewer leaves, when the browser ends, and when no
   one is present. A tunnel through the hub kept a browser alive for 40+
   minutes after its tab was closed (measured, 10-25).
8. **The password is read from a file**, through a setting that names its path
   (Dr K, 10-26). Until the Grid's Secret is live, the nodes use the chart
   default `secret`, and the work is built and tested against that.
9. **Lazy-load noVNC as a seventh file, `live.js`** (Dr K, 10-27):
   - it has its own 64 KB gzip budget;
   - the admin budget goes from 50 to 55 KB;
   - the six-file guard becomes seven;
   - the route is public, `no-cache`, with an ETag.
10. **Dial `<grid.url>/session/<session_id>/se/vnc`** (Dr K, 10-27).
    - The address is built from the record's Grid id and offered only when
      `ran.live_view` is true. No `se:vnc` is stored.
    - The proxy reaches the hub inside the cluster, never through the
      ingress, so the ingress block in ruling 2 does not affect it.
11. **The proxy answers the VNC handshake** (agent's call, confirmed by Dr K,
    10-27).
    - Toward the node it does RFB 3.8 security: VNC auth when offered and a
      password is configured, None when that is all the node offers.
    - Toward the browser it offers None. The page never holds the password.
    - DES comes from `cryptography`.
12. **One socket opener** (agent's call, confirmed by Dr K, 10-27).
    `bidi/connection.py` gains `dial()`, and the tunnel never imports
    `websockets`. The tunnel's logic is a plain module, and the WebSocket
    route lives in `http/admin/`.
13. **A visible tab keeps the view open** (Dr K, 10-27). While its tab is
    visible, the page sends a presence heartbeat. A hidden or closed tab goes
    quiet, and the proxy drops it after a short grace. In Control, input
    counts as presence too.
14. **No hard cap** (Dr K, 10-27). There is no limit on how long a visible tab
    keeps the view, and with it the browser, alive. There is no limit on
    viewers per session.
15. **The defaults** (agent's calls, confirmed by Dr K, 10-27):
    - the signed link's TTL is 60 s (and `links.sign` rounds it up; see
      *Getting in*);
    - the heartbeat is every 10 s;
    - the grace is 30 s and configurable;
    - there is no auto-reconnect;
    - presence and Control input `touch` the session in the monitor.
16. **Watch is enforced by the proxy, not only by the page** (Dr K, 10-27).
    - Each tunnel carries its viewer's mode. In Watch, the proxy drops input
      instead of forwarding it, so a page that ignores the toggle still
      cannot type.
    - Switching to Control is a message on the same socket.
    - This is the per-viewer gate the "a person has control" round needs, and
      the mechanism is built now.
    - Paste is Control only.
17. **An audit line for every connect, mode switch and close** (Dr K, 10-27).
    It names the admin's identity, the workspace, the session, the mode and
    the close reason. It never contains a frame or a keystroke. See Open 1 for
    how "the session" is named.
18. **The "live" renames** in `design/live.md` are this issue's (Dr K, 10-26).
19. **#86 reuses the unavailable state** (Dr K, 10-26). The "why" is one
    tooltip, and #86 sets its headless reason.

## Research

Checked on 10-25 against the cluster's Grid: `4.48.0-20260905`, chart 0.59.1,
Chrome 152. The issue body has the full record.

- **The node** (docker-selenium `NodeBase`):
  - Xvfb runs on `:99`.
  - x11vnc runs on 5900 with `-forever -shared`, so several viewers can
    connect at once.
  - websockify and noVNC 1.6 run on 7900.
  - `SE_VNC_PASSWORD` is the chart's Secret, `secret` by default.
    `SE_VNC_NO_PASSWORD` sends no challenge. `SE_VNC_VIEW_ONLY` applies to the
    whole node, so it is no use per viewer.
- **The session advertises it.** When all three `SE_START_*` are on, the
  session's capabilities carry `se:vncEnabled=true`,
  `se:vnc=ws://<hub>/session/<id>/se/vnc` and `se:vncLocalAddress`.
  `ran.live_view` is `se:vncEnabled` (`core/actions.py:160`).
- **The hub proxies it.** `ProxyNodeWebsockets` goes hub → node `:5555` →
  `:7900` → x11vnc. The hub's basic-auth filter does not cover WebSocket
  upgrades. The VNC challenge is classic VNC auth: DES, at most 8 characters,
  answered end to end.
- **Keep-alive.**
  - VNC frames through the hub count as session access for the Grid's reaper.
    A WebSocket ping does not (measured for BiDi, `bidi/connection.py`
    `PING_INTERVAL`).
  - noVNC asks for a frame continuously, so a connected viewer keeps its
    browser alive whatever it does.
  - The hub does not tear the tunnel down when the viewer goes.
- **noVNC 1.7.0** (npm `@novnc/novnc`, MPL-2.0):
  - 189,347 B minified, 56,551 B gzip (bundlephobia);
  - `type: module`, `exports: ./core/rfb.js`, no dependencies;
  - API: `new RFB(target, urlOrChannel, {credentials, …})`, `viewOnly`,
    `scaleViewport`, `sendKey`, `clipboardPasteFrom`, and the events
    `connect`, `disconnect` and `credentialsrequired`.
- **DES in Python.** The stdlib has none.
  `cryptography.hazmat.decrepit.ciphers.algorithms.TripleDES` given `key * 3`
  is single DES: 64-bit keys are deprecated since 47.0.0, and the docs say to
  expand them yourself. `cryptography` already arrives with FastMCP's
  `JWTVerifier` (RS256, `http/auth.py`).
- **No WebSocket route exists yet.** `mcp.custom_route` makes HTTP routes.

## Design

### The shape

```
admin page ──GET /admin/workspaces/{key}/live──► admin door ─► {url, heartbeat, grace}
     │                                                          (signed, 60 s)
     └──WebSocket url──► live socket route ──dial()──► hub /session/<id>/se/vnc ─► node ─► x11vnc
             ▲   text: presence, mode            │
             └── binary: RFB ◄──── tunnel: handshake, client-message gate, timers
```

Every tunnel is an asyncio task on the loop. It holds no worker thread, and it
takes no session lock: it is not a WebDriver call. A person's keystrokes and
an agent's call can therefore interleave. That is what the "a person has
control" round settles.

### Config: the `live` section

`LiveSettings` in `config.py`:

| Setting | Env | Default | Meaning |
|---|---|---|---|
| `live.enabled` | `LIVE_ENABLED` | `true` | offer the live view at all |
| `live.password_file` | `LIVE_PASSWORD_FILE` | none | the path of the VNC password, the mounted Secret |
| `live.grace` | `LIVE_GRACE` | `30` | seconds a viewer may send no presence before it is dropped |

`live` has no underscore and is no shell variable, so it meets `config.py`'s
naming rules. *Agent's call:*

- The password file is read **per connect**, so a rotated Secret needs no
  restart. Surrounding whitespace is stripped, which takes the trailing
  newline of a mounted file.
- When the file is configured but unreadable, the viewer is refused with a
  reason. It never falls back to None quietly.
- When no file is configured, only None is accepted upstream. A node that asks
  for a password fails with `this Grid asks for a VNC password and
  live.password_file is not set`.
- A password longer than 8 characters is used for its first 8, as x11vnc
  does.
- `grace` must be at least 15. The heartbeat is fixed at 10 s, and the page
  learns `grace` from the mint answer, so the two cannot drift.

### Getting in

**`GET /admin/workspaces/{key}/live`** sits behind the admin door, like
everything else under `/admin`.

- It answers `{url, heartbeat: 10, grace}`.
- `url` is the socket's mounted path, signed. The signature binds three
  things:
  - the path `/admin/workspaces/{key}/live/socket`, so one URL grants one
    workspace's view;
  - **the viewer**, the identity `admit()` returned (ruling 17), carried in
    the query as `by`;
  - the expiry.

  `links.sign` covers only path and expiry today. A variant that adds one
  bound field is needed, and how to write it is the builder's choice. Either
  way, `by` cannot be changed without breaking the signature, and no existing
  link's signature can open a socket: the paths differ.
- The TTL is 60 s. `links.sign` rounds expiries up to `EXPIRY_STEP` (600 s), so
  a link really lasts between 10 and 11 minutes. It is checked only when the
  socket connects. A view that is already open is not cut off when its link
  expires.
- A refusal is a 404 with a reason. The reasons are: `this workspace has no
  browser open`, `this browser has no live view`, and `the live view is
  switched off`. The tab is greyed in all three cases, so a 404 means the
  state changed in the meantime.
- On a server with no token, the URL is unsigned like `events_url`, and `by`
  is `open`.

**The socket route** (`/admin/workspaces/{key}/live/socket`) is the server's
first WebSocket route. FastMCP's `custom_route` makes HTTP routes only, so the
plan finds the supported way to mount a Starlette `WebSocketRoute` under the
mount on FastMCP 4, and pins it with a test.

- It admits a signed link through `answer.stream_door`, like `/admin/events`.
  Anything else must pass the admin door.
- **It accepts first and refuses by close code** *(agent's call)*. A browser
  sees a refused upgrade only as `1006`, so the page could not say why.
- After admitting, it reads the record once, in a thread: the Grid id and
  `ran.live_view`. Then it hands over to the tunnel.

### The tunnel (a plain module, `live/`)

No Starlette and no protocol imports. It is added to `test_boundaries`' plain
layers. It talks to the viewer through a small interface: receive text or
binary, send binary or text, close with a code and reason. The route adapts
Starlette's WebSocket to that interface, and the tests use a fake.

**Dial.**

- `bidi/connection.py`'s `_connect` becomes the public `dial(url, *,
  max_size)`: the one place a socket to the Grid is opened, pinged and closed.
  `test_only_the_bidi_client_holds_a_socket` is unchanged.
- The URL is `grid.url` with `http(s)` swapped for `ws(s)` and
  `/session/<id>/se/vnc` appended. Any userinfo in `grid.url` goes along.
- `max_size` is large enough for a framebuffer update (16 MiB, as BiDi uses).

**The handshake (ruling 11).** The upstream side is done first. If it fails,
the viewer is closed with a reason before the page is told it is in.

1. *Upstream.* Read the server's 12-byte version. Anything but 3.8 closes with
   `the Grid's VNC server speaks <version>; 3.8 is required`. Reply
   `RFB 003.008\n`. Read the security types.
   - **2 (VNC auth)** offered and a password configured: read the 16-byte
     challenge. Encrypt it DES-ECB with the password, zero-padded or cut to 8
     bytes, each byte's bits reversed (the VNC quirk). Send it. Read the u32
     SecurityResult, and on failure the reason string.
   - **1 (None)** only: take it.
   - Neither: close, naming what the node offered.
2. *Downstream.* Send `RFB 003.008\n`. Read the viewer's version. Offer one
   type, `[1]`. Read the choice. Send SecurityResult 0.
3. *Pipe.* From the server to the viewer, bytes pass through as they come.
   From the viewer to the server, they pass through **the gate**.

WebSocket frames are not aligned with RFB messages on either side. Both
handshakes read from a byte buffer.

**The gate (ruling 16).** The viewer's stream is parsed into whole client
messages. That is the only way to tell input apart, because noVNC sends
`FramebufferUpdateRequest`s continuously. Each message is forwarded or dropped
whole, according to the tunnel's mode:

| Type | Message | Watch | Control |
|---|---|---|---|
| 0 | SetPixelFormat (20 B) | forward | forward |
| 2 | SetEncodings (4 + 4n) | forward | forward |
| 3 | FramebufferUpdateRequest (10 B) | forward | forward |
| 150 | EnableContinuousUpdates | forward | forward |
| 248 | Fence | forward | forward |
| 4 | KeyEvent (8 B) | **drop** | forward; **input** |
| 5 | PointerEvent (6 B) | **drop** | forward; **input** |
| 6 | ClientCutText (8 + len; extended form when len < 0) | **drop** | forward; **input** |
| 255 | QEMU client message (QEMU extended key event, …) | **drop** | forward; **input** |
| 253 | gii (input devices) | **drop** | forward; **input** |
| 250 | xvp (shutdown, reboot) | drop | **drop** |
| 251 | SetDesktopSize | drop | **drop** |
| anything else | | close `4005 unknown VNC message` | same |

- *Agent's call:* the gate is an **allowlist**. Watch forwards only the five
  rows that ask for pictures. An unknown type closes the tunnel, because the
  parser could no longer find message boundaries, and guessing would forward
  input in Watch.
- 250 and 251 are never forwarded. Nothing in the UI sends them, and a resize
  changes the screen the agent's screenshots see.
- The plan checks the table against every message noVNC 1.7 can send
  (`core/rfb.js`, `RFB.messages`), with each one's length rule, and a test
  holds it.
- *Agent's call:* the gate is the tunnel's only way to forward the viewer's
  bytes. The next round gates a viewer by refusing or revoking its Control,
  and no other change is needed.

**Control messages: text frames on the same socket.** The page sends JSON as
text and noVNC sends binary, so the two never mix.

| From | Frame | Effect |
|---|---|---|
| page | `{"type":"presence"}` | resets the grace timer |
| page | `{"type":"mode","mode":"watch"\|"control"}` | asks for a mode |
| proxy | `{"type":"mode","mode":…}` | the mode now in force |

- A tunnel starts in **Watch**, because the tab opens on Watch (`design/live.md`).
- The proxy's answer is the truth, and the toggle shows it. In the next
  round, a refused Control is an answer of `watch`, so the page needs no
  change.
- A mode change applies from the next whole client message.
- A text frame that is not one of these closes `4006 bad control message`.
- Text from the page may arrive at any time, including during the handshake.

**Presence and teardown (rulings 7, 13, 14).** Each tunnel has one timer, of
length `live.grace`. It is reset by a presence frame, and by every *input*
message forwarded in Control. Five things end a tunnel, each with a close code
the page shows (codes are the agent's call):

| Cause | Code | Reason (≤ 123 bytes) |
|---|---|---|
| the grace ran out | 4000 | `nobody was watching` |
| `session.ended` for this Grid id (`end_browser`, the admin's End, a reopen, `gone`/`lost`) | 4001 | `the browser ended` |
| the hub's socket closed | 4002 | `the Grid closed the live view` |
| the handshake or the password failed | 4003 | what the node said, or the password reason above |
| refused at connect: no browser, no live view, switched off, unsigned or expired | 4004 / 4401 | the reason |
| the server is stopping | 1001 | `the server is stopping` |
| the viewer closed | — | both sides close; nothing to tell |

- One bus subscriber, `live`, maps a Grid id to its open tunnels and closes
  them on `session.ended`.
- The registry is process memory, like every other per-session map: one
  replica.
- Closing a tunnel always closes both sockets.

**The monitor (ruling 15).** At most once per heartbeat interval, a presence
frame or a forwarded input calls `monitor.touch(grid_id)`. That keeps capture's
deadline from closing its BiDi socket while the browser is kept alive by a
viewer. No new watch reason is added: the hub's socket closing, and
`session.ended`, already cover a session that is gone. The keep-alive itself
needs nothing from us. The tunnel's own VNC frames are the Grid's activity,
and after a drop the Grid's idle timer runs again.

### The audit line (ruling 17)

The `kubed.selenium_flow.live` logger, at INFO, writes one line per event:

```
live: <who> opened the live view of <workspace> (<session>) in watch
live: <who> switched to control in <workspace> (<session>)
live: <who> left the live view of <workspace> (<session>) after 12m04s in watch: nobody was watching
```

- `<who>` is `admin` for the server token, the OIDC principal's
  `preferred_username` (else `sub`), or `open` on a server with no token.
  Over the signed link it is the `by` the mint endpoint signed.
- `<session>` is decided by Open 1.
- A refused connect is a WARNING line naming who and why: an expired link, a
  bad signature, a failed password.
- **Never** logged: a frame, a keystroke, paste text, the URL's query
  (signature, `exp`, `by` raw), the password, or the Grid id (AGENTS.md;
  `test_no_log_line_formats_a_grid_id`). A test captures the logger through a
  scripted session with key events and a ClientCutText, and asserts that none
  of their bytes, and no Grid id, appear.

### The UI

`design/live.md` is the design. What this spec adds is how it meets the
server.

- **`live.js`** (ruling 9): a third Vite build, `--mode live`, with
  `codeSplitting: false`. Its entry `src/live.ts` re-exports noVNC's `RFB`
  and nothing else. The Live pane `import()`s it from `ROOT` + mount on the
  tab's first open (`/* @vite-ignore */`). If the import fails, the pane shows
  the unavailable state. The file keeps noVNC's MPL-2.0 notice and source
  link.
- **The socket.** The pane opens the WebSocket itself and gives noVNC a
  *channel*: a small wrapper that passes binary frames to noVNC and keeps text
  frames for the pane. noVNC must never see a text frame. The plan checks
  which properties 1.7's `Websock.attach` requires of a channel.
- **noVNC options.** `scaleViewport: true`, `resizeSession: false`, and
  `viewOnly` mirroring the mode the proxy last answered. That is a courtesy
  only: ruling 16 is the gate.
- **Presence.** Every `heartbeat` seconds while `document.visibilityState ===
  'visible'`. On `visibilitychange` to visible, one is sent at once. A hidden
  tab sends none.
- **Watch | Control** sends a mode frame and moves the toggle when the proxy
  answers. Control adds the 2 px accent outline.
- **Paste** (📋) is enabled only in Control (ruling 16). Send types the text
  and stays in Control. In Watch the button is greyed, with a tooltip saying
  so. *Agent's call:* this departs from `design/live.md`'s "Send switches to
  Control", because ruling 16 makes paste Control only. How the text is typed
  is Open 2.
- **Fullscreen** uses the Fullscreen API on the pane, styled like the
  recording lightbox. Esc and Close both exit.
- **States.**
  - `connecting` lasts until noVNC's `connect` event.
  - `disconnected` follows any close. Its tooltip is the close reason, beside
    a `Reconnect` that mints a new link. There is no auto-reconnect (ruling
    15).
- **Unavailable** (ruling 19). One function in the pane, `liveUnavailable(row)`,
  returns the tooltip text or null, and #86 adds the headless branch to it.
  Today's reasons are `no live view · no browser`, `no live view · this Grid
  has no VNC` (`ran.live_view` false), and *(agent's call)* `no live view ·
  switched off`. For the last one, the admin payload gains `live_enabled`.
- **The renames** (ruling 18), from `design/live.md`:
  - the browser pill `live` / `idle` becomes `open` / `idle`;
  - the list's badge becomes a bare dot, with words only when degraded;
  - `Captured | ● Stream`, and `Stream · N messages`;
  - the heading `Live workspaces` becomes `Workspaces`.

### Bundle and CI (ruling 9)

- `ui/package.json`: `@novnc/novnc` pinned. `build` and `dev` gain `vite build
  --mode live`.
- `ui/vite.config.ts`: the `live` surface, which has no shell and no CSS. Its
  `publicDir` is false.
- `ui/scripts/size.mjs`: `admin` 55 KB, noted like the 45 → 50 raise ("admin
  raised 50 -> 55 KB: carries #83's Live tab"), and `live` 64 KB, measured on
  `live.js` alone.
- `.github/workflows/ui.yml`: *Six Files* becomes *Seven Files*, with
  `live.js` in the expected list. The *Bundle Guard* may stay over every file.
- **The route** `GET {prefix}/live.js` is unauthenticated and serves one fixed
  file with no path parameter. It answers `application/javascript`,
  `Cache-Control: no-cache` and an ETag, with 304 on a match, like the page.
  It is a 404 when the build has no `live.js`.
  - `page.py`'s `ui_built` and `_stamp` know only html, css and js per
    surface, so this gets its own small read and ETag.
  - `tests/golden/admin-routes.json` gains the route, and the socket route.
- `pyproject.toml` declares `cryptography` (with a floor at 43, where
  `decrepit` arrived), with the usual comment: imported directly, arrives with
  FastMCP.

### The Grid side, and the ingress

These are the Grid repo's, and selenium-flow does not depend on the order they
land in:

- the ESO generator and Secret;
- the chart's `secrets.create: false` and `secrets.nameOverride`;
- the Secret mounted into selenium-flow's pod, with `LIVE_PASSWORD_FILE` set;
- the ingress refusing `/session/*/se/vnc`.

**The proxy never goes through that ingress** (ruling 10). The ingress that
serves the admin UI must still pass WebSocket upgrades for
`<mount>/admin/workspaces/*/live/socket`.

## Out of scope

- The "a person has control" workspace state: the agent holding off, the
  browser kept alive. Only its gate is built (ruling 16).
- The live view in `show` / MCP Apps (ruling 6). It would have to inline
  noVNC, and the app is at 80.6 of 110 KB.
- Non-admin viewers, which depend on #66.
- Neko or any WebRTC streamer.
- Filtering the server→viewer stream. The remote clipboard (`ServerCutText`)
  reaches noVNC, and the UI does not surface it.
- A cap on duration or viewers (ruling 14).

## Tests and checks

**Unit tests, `live/`, against a fake viewer and a fake upstream:**

- **The handshake:**
  - VNC auth, against a known DES vector;
  - None only (`SE_VNC_NO_PASSWORD`);
  - a wrong password, with its reason passed on;
  - a node asking for a password when none is configured;
  - a configured file that is unreadable;
  - a non-3.8 server;
  - every handshake read split across frames.
- **The gate:**
  - every row of the table, in both modes;
  - messages split and coalesced across frames;
  - an unknown type closing the tunnel;
  - a mode switch applying from the next message;
  - proof that Watch forwards no input byte when the "page" sends key and
    pointer events anyway.
- **Presence:**
  - the grace expiring;
  - presence and Control input resetting it, and Watch input not resetting
    it;
  - the `touch` throttle.
- **Teardown:** each cause in the table, with both sockets closed and the
  right code.
- **The audit:** each line's shape, and the never-logged test.

**Elsewhere:**

- the mint endpoint: the admin door, the three 404s, the signed `by`, and an
  expired or altered link refused at the socket;
- config: load, `grace` below 15 refused;
- the `live.js` route: 200, 304 and 404;
- `test_boundaries`: `live/` plain; the `websockets` and Grid-id guards
  unchanged.
- **UI (vitest):**
  - the dynamic import mocked;
  - the channel wrapper keeping text frames from noVNC;
  - presence on `visibilitychange`;
  - the toggle following the proxy's answer;
  - paste disabled in Watch;
  - `liveUnavailable`;
  - the renames.

**No integration flow.** A flow cannot watch a VNC stream (AGENTS.md: less is
more).

**The checks:**

- `ruff check .` and `pytest`;
- `npm --prefix ui ci && npm --prefix ui run build`, then `test`, `check`,
  `lint` and `size`.

**One CHANGELOG line**, for example: "Watch, or take the keyboard of, a
workspace's live browser from the admin UI's new Live tab."

**AGENTS.md** gains a short section:

- the proxy owns the tunnel's teardown;
- a visible tab keeps a browser alive with no cap;
- Watch is enforced by the gate, and the gate is an allowlist;
- `dial()` is the one socket opener;
- the audit line, and what it never contains.

## Open

1. **How the audit line names "the session"** (Dr K, asked 10-27). Ruling 17
   asks for the session. AGENTS.md forbids a Grid id in any log line, and
   `test_no_log_line_formats_a_grid_id` holds that. The reason is real: the
   Grid id is exactly what opens `/session/<id>/se/vnc` on the hub. The
   agent's proposal is to name it by the record's `started` time (`session
   started 14:02:11`). That is unique within a workspace and opens nothing.
2. **How paste types** (the plan measures it on the Grid).
   - (a) `rfb.sendKey` per character: Latin-1 keysyms are the code point,
     others `0x01000000 + cp`, newline is `0xff0d` and tab `0xff09`.
   - (b) `ClientCutText` and then Ctrl+V. Whether that works depends on which
     X selection x11vnc sets.
   - The preference is (a) if x11vnc types a non-Latin character into Chrome,
     else (b). Either way the text is capped (10 000 characters, the agent's
     call) and never logged.
3. **To verify while planning:**
   - noVNC 1.7's channel requirements;
   - whether noVNC uses top-level await (fine at `es2022`);
   - every client message type it sends;
   - how FastMCP 4 mounts a `WebSocketRoute`;
   - that uvicorn in the image has a WebSocket implementation.

## Where the code is (checked on main, 2026-10-27)

- `core/actions.py:160`: `ran.live_view` from `se:vncEnabled`.
  `workspace/store.py:145, 309`: `ran` on the record.
- `core/browser.py:386`: `Grid.sessions()` reads `se:vnc` for display only.
- `bidi/connection.py:108`: `_connect`, which becomes `dial()`.
  `PING_INTERVAL` (53) says that a ping is not activity.
- `http/links.py`: `sign`, `signature`, `refusal`, `DEFAULT_TTL`,
  `EXPIRY_STEP`.
- `http/answer.py:139`: `stream_door`. `http/auth.py:238`: `AdminDoor.admit`,
  which returns the `Principal`.
- `http/admin/workspaces.py`:
  - 574: `admin_workspaces`, which mints `events_url`;
  - 596: `/admin/events`;
  - 501–560: the per-workspace payload.
- `http/admin/page.py`: `_build` (it inlines), `ui_built`, `_stamp`, `mount`.
- `principal.py`: `Principal`, `opener()`, `ADMIN`.
- `monitor/monitor.py`: `touch`, `ended`. `monitor/events.py`: `subscribe`.
- `config.py`: the `Section` subclasses.
- `secrets.py:724`: the existing audit-line style.
- `tests/test_boundaries.py`:
  - 374: the `websockets` guard;
  - 472: the Grid-id log guard;
  - plus the plain-layers list.
- `ui/vite.config.ts`, `ui/scripts/size.mjs`, `ui/package.json`,
  `.github/workflows/ui.yml` (*Six Files*), `tests/golden/admin-routes.json`.
- UI for the renames: `ui/src/lib/WorkspaceSummary.svelte`,
  `ui/src/lib/WorkspaceList.svelte`, `ui/src/admin/WorkspacesView.svelte`,
  `ui/src/admin/live.svelte.ts` and `ui/src/admin/ConsolePane.svelte` (Network
  shares its toggle; the plan finds where). The tabs are in
  `ui/src/admin/WorkspaceDetail.svelte` and `router.svelte.ts`.
