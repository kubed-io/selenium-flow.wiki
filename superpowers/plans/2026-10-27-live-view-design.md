# Live view: watch, and type into, a workspace's browser from the admin UI

> **History.** Shipped in #88, from issue #83. What it asked for now lives in the living spec:
> [live-view-and-control](../specs/live-view-and-control.md) (LIVE-2 to LIVE-14 and LIVE-36 to
> LIVE-41). The rulings hold as follows: the Grid's own VNC with the hub as the only door and one
> generated password in rulings 1 to 4 and 8 (LIVE-6; the ingress and the Secret are the Grid
> repo's); the tunnel's life, the visible tab and no hard cap in rulings 7, 13 and 14 (LIVE-12 to
> LIVE-14); the hub address and the proxy answering both handshakes in rulings 10 and 11 (LIVE-5,
> LIVE-7, LIVE-8); the defaults, the 60 s exact link and `by` in rulings 15 and 30 (LIVE-3,
> LIVE-12, LIVE-41); the gate and Watch enforced by the proxy in rulings 16 and 21 to 25 (LIVE-9 to
> LIVE-11, LIVE-17); the audit line in rulings 17 and 20 (LIVE-39, LIVE-40); the socket mount in
> ruling 26 (LIVE-4); `live_enabled` in ruling 32 (LIVE-2); paste through WebDriver in rulings 31
> and 34 (LIVE-36 to LIVE-38). Rulings 5 and 6 are scope (no `open_session` option, no live view in
> `show`). Rulings 9, 12, 18, 19, 27 to 29 and 33 shape the page, the build and the code layout and
> belong to [admin-ui](../specs/admin-ui.md) and the code.
> **Overtaken:**
> - Ruling 35 (nothing is refused or paused while a person has control, the notice is a text block
>   with its own words) is replaced by [the control design](2026-10-27-live-control-design.md):
>   calls are refused (LIVE-21 to LIVE-24) and the notice is structured (LIVE-25, LIVE-26).
> - The mode `requested` joins `watch` and `control` on the socket (LIVE-11, LIVE-17), and
>   `Tunnel.on_ask` replaces the `may_control` check that always said yes.
> - The mint's 404 reasons gain `this browser is headless: it has no live view` (LIVE-2).
> - `dial` is wrapped by `bidi.connection.open_socket`, which the live socket uses.
> - Paste cuts the text to 10,000 characters and says how many it typed, where the design reads as
>   a cap (LIVE-37).
> - Audit: a new `asked for control` line exists, and the `left` line names the mode (LIVE-39).

**Status: APPROVED 2026-10-27 (Dr K, on #83). Finished on pull request #88.**
Rulings 1–20 are settled. Rulings marked *agent's call* were told to Dr K on the
issue, or were first written here, and Dr K approved the spec with them in it.
Rulings 21–30, 32 and 33 are the plan's. They come from checking this spec
against the code at the head of `issue-83`, and against noVNC 1.7.0's own
source, FastMCP 4.1 and uvicorn. Round 2 on #88 brought three changes from Dr K:
- ruling 31, measured on the cluster;
- ruling 34, paste through WebDriver;
- ruling 35, telling the agent that a person took control.

The agent's calls inside those are marked. Nothing is open.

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
    - the signed link's TTL is **60 s exactly, with no rounding** (Dr K,
      10-27, on #88). It is the one credential that can type into an agent's
      browser, and it is checked only when the socket connects, so a link
      rounded up to `EXPIRY_STEP` would be a ten-minute window if it leaked.
      Every other signed link keeps its rounding (see *Getting in*);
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
    the close reason. It never contains a frame or a keystroke. Ruling 20
    says how the session is named.
18. **The "live" renames** in `design/live.md` are this issue's (Dr K, 10-26).
19. **#86 reuses the unavailable state** (Dr K, 10-26). The "why" is one
    tooltip, and #86 sets its headless reason.
20. **The audit line names the session by its start time** (Dr K, 10-27, Open
    1). The rule against Grid ids in logs stands, because the Grid id is
    exactly what opens `/session/<id>/se/vnc` on the hub. The line says
    `session started 2026-10-27T14:02:11Z`, from the record's `opened_at` in
    UTC to the second, or `an unknown session` when the record has none. It
    is unique within a workspace and opens nothing.

**The plan's rulings** (round 1 on #88; Dr K reads them on the pull request):

21. **The gate table is noVNC 1.7.0's own messages, with their lengths**
    (checked against `RFB.messages` in `core/rfb.js`; see *The gate*). Two
    rows of the draft change:
    - `253` (gii) goes. noVNC 1.7 never sends it, and its length field takes
      its byte order from a flag bit. Like any other type the table does not
      list, it closes the tunnel.
    - `255` is only subtype 0, QEMU's extended key event, which is 12 bytes.
      noVNC sends no other subtype. Any other subtype closes the tunnel.
22. **SetEncodings is forwarded without ExtendedMouseButtons.** noVNC sends a
    7-byte PointerEvent, with the mask's top bit set, once the server has
    accepted that pseudo-encoding. A server that has not accepted it reads 6
    bytes. If the gate and the node disagreed about where a message ends, a
    crafted pointer event in Control could slip a `SetDesktopSize` past the
    gate. The proxy removes `ExtendedMouseButtons` from every SetEncodings,
    so the node never accepts it, and a PointerEvent is always 6 bytes. The
    only cost is mouse buttons 8 and up.
23. **The proxy always sends `shared = 1` in ClientInit**, whatever the
    viewer asked for. Unless the server is told to treat every client as
    shared, a VNC server drops every other client when one connects
    non-shared. That would end the other viewers, and anyone else on the
    Grid UI. Forcing the flag costs nothing whatever x11vnc's flags are.
24. **A client message over 1 MiB closes the tunnel** with `4007 VNC message
    too large`. ClientCutText carries a length the page chooses, and the
    gate must not buffer two gigabytes to find where it ends. SetEncodings
    at its largest is 262 KB.
25. **The viewer's handshake insists on 3.8.** The proxy sends
    `RFB 003.008\n` and offers only None (`[1]`). Any other version back, or
    any other choice, closes the tunnel with `4003`. noVNC always answers
    3.8 to a 3.8 server.
26. **The socket is mounted through FastMCP's route list.** FastMCP 4.1 has
    no WebSocket decorator. `custom_route` makes only HTTP `Route`s. The app
    that `mcp.run()` serves is built from `mcp._additional_http_routes`, a
    `list[BaseRoute]` that goes unchanged into `Starlette(routes=...)`. One
    helper, `http/admin/live.websocket_route`, appends a `WebSocketRoute`
    there. A test connects through `mcp.http_app()`, so a FastMCP release
    that changes this fails loudly.
    - FastMCP's bearer middleware lets an unauthenticated WebSocket through,
      and so does the Host/Origin guard. The route admits for itself, as
      every admin route does.
27. **uvicorn: what it runs and what it logs.**
    - FastMCP runs uvicorn with `ws="websockets-sansio"`. `websockets`
      arrives with FastMCP and with this repository, so the image has a
      WebSocket implementation.
    - uvicorn writes a WebSocket's accept or refusal to `uvicorn.error`, and
      the line holds the full path and query: the workspace, `sig`, `exp`
      and `by`. `access_log` rewrites those lines to the route template, as
      it already does for access lines.
    - When it stops, uvicorn closes open sockets itself before the lifespan
      runs. The plan checks which code it sends (1012 is expected). The
      tunnel reads a viewer close of 1012 as `the server is stopping`. A
      1001 is a browser closing its tab, and reads as the viewer leaving.
28. **noVNC 1.7 uses top-level await.** `core/util/browser.js` awaits its
    WebCodecs probe at module scope. The `live` build keeps `target:
    es2022`, where that is allowed. A browser that cannot load the module
    shows the unavailable state, as ruling 9's failed import does.
29. **The channel noVNC is given.**
    - `Websock.attach` checks, by name, for `send`, `close`, `binaryType`,
      `onerror`, `onmessage`, `onopen`, `protocol` and `readyState`. It looks
      only at the object's own keys and its immediate prototype.
    - `readyState` may be WebSocket's numbers.
    - noVNC reads `new Uint8Array(e.data)` with no type check, so a text
      frame would arrive as zero bytes, or as N zero bytes for a numeric
      string. The wrapper hands noVNC only ArrayBuffers.
30. **Binding `by` into the signature.** `links.signature` gains an
    optional bound value, signed as `"{path}:{expires}\0{by}"`. A path never
    holds a NUL, so no file link's message can equal a socket link's.
    Without `by`, a signature is byte for byte what it is today.
31. **VNC keystrokes cannot carry paste** (*measured*, Dr K, 10-27, Open 2).
    - **How it was measured.** On the cluster's Grid, against a Chrome node,
      through the hub's `/se/vnc` with RFB 3.8 and a shared ClientInit. One
      KeyEvent down and up per character went into a focused textarea, with
      keysyms as noVNC sends them: Latin-1 as is, everything else as
      `0x01000000 + code point`.
    - **What arrived.** `héllo – 日本 ✓` on a fresh node arrived without its
      en dash. Legacy keysym `0xaaa` was dropped.
    - **Why.** x11vnc maps a keysym the keyboard lacks onto a small pool of
      spare keycodes, about 8 to 10 here. After that, every non-ASCII key is
      dropped silently, Latin-1 included, slow or fast. One occasionally
      drops before the pool runs out. ASCII and Return always arrived.
    - **The comparison.** The same string through WebDriver (`write`) arrived
      whole: `héllo – 日本 ✓ γ ñ¿ ΩЖ中文★© ø†‡√∑≠`.
    - **(b) is no better.** Without the extended clipboard, which x11vnc does
      not offer, noVNC's `clipboardPasteFrom` turns every character above
      U+00FF into `?`.
    - **So paste goes through WebDriver** (ruling 34). Typing in Control
      stays VNC keystrokes, with the measured limit: ASCII is reliable, and
      non-ASCII is not, past a handful of symbols per node.
32. **`live_enabled` is a top-level field of the workspace payload**, beside
    `workspaces`, in both `GET /admin/workspaces` and the pushed stream. It
    is one fact about the server, not about a row.
33. **The renames reach the MCP App's workspace view** (`ContextView`), which
    draws the same `live` / `idle` pill. It becomes `open` / `idle` too, so
    the word means one thing everywhere. The local compose Grid gets
    `SE_VNC_NO_PASSWORD=true` and loses its published `7900`. Locally, too,
    selenium-flow is the only door, and no password file is needed.

**Round 2 on #88** (Dr K, 10-27):

34. **Paste goes through the write action, not VNC** (Dr K).
    - The popover posts its text to an admin endpoint. selenium-flow types it
      **at the focused element**: the one the person clicked through the
      view, wherever the caret is, without clearing.
    - It uses the same WebDriver path as `write`: `element.send_keys` inside
      a `Recipe`, under the workspace's one-call-at-a-time lock, so it waits
      for an agent call in flight.
    - It descends into a focused iframe and into `shadowRoot.activeElement`.
    - It does not go through `press_key` without a selector, which sends to
      `<body>` and so blurs what the person focused.
    - Paste is Control only (ruling 16).
    - **One trailing newline is dropped** (Dr K, 10-27), `\n` or `\r\n`.
      It is the usual leftover of a terminal copy, and it would submit a
      form. Newlines inside the text still type, so a multi-line paste into
      a textarea works. The popover carries no hint.

    *Agent's calls:*
    - The endpoint is `POST /admin/workspaces/{key}/live/paste`, with
      `{"text": …}`, and it answers `{"typed": <characters>}`.
    - It is the admin's, like End: it is not a capability, and has no tool
      (AGENTS.md: "The admin surface is HTTP endpoints and the UI, never
      tools").
    - **Control is checked on the server.** The request's viewer, by
      `viewer_of`, must hold a tunnel in Control on this workspace, or the
      answer is `409 paste needs Control: switch the live view to Control
      first`.
    - **It never opens a browser.** It reads the browser as
      `Workspaces.browser` does, so a reaped one is a `404 this workspace has
      no browser open`, never a reopen.
    - **It descends from the top document and goes back to it.** Frame
      switches are Grid-side and sticky (AGENTS.md), and WebDriver cannot say
      which frame the agent had selected. So when the agent's context is
      inside a frame, by `window !== window.top`, the paste is refused with
      `400 the agent is working inside a frame, and a paste would move it out
      of it: type this in Control instead`. Otherwise the paste switches back
      to the top document when it is done, which is where it found the
      agent.
    - **Nothing focused** (the active element is `<body>`, or none) is `400
      nothing in the browser has focus: click where the text goes, then
      paste`.
    - **The cap and the browser's limits.** The text is capped at 10 000
      characters, after the trailing newline is dropped from what was sent.
      The popover's box takes no more (`maxlength`, which counts UTF-16
      units, so never more than the server's cap). A browser driver that refuses a character, as ChromeDriver
      refuses one outside the Basic Multilingual Plane, is `400 this browser
      cannot type some of these characters (emoji, for one)`.
    - **The audit line counts.** `live: drk pasted 42 characters into w1
      (session started …)`, and never the text.
35. **The agent learns that a person took over** (Dr K). This is the
    toggle's other half: when a person takes control, the agent driving that
    workspace has to know.
    - While any viewer of a workspace is in Control, the workspace is
      *controlled*, with who and since when.
    - Every MCP tool result for that workspace carries a short notice.
    - When the last controller goes back to Watch, closes or is dropped, the
      next result says control was handed back, once.
    - A call already in flight finishes normally. Nothing is refused or
      paused: holding off, and pausing observation or recording, is still the
      next round.
    - The state lives with the tunnels, not in the stored workspace record.
      A restart drops every tunnel, and so every controller.

    *Agent's calls:*
    - **The words.**
      - Controlled: `<who> took control of this browser at 01:42 UTC and may
        be typing in it; check with them before acting.`
      - Handed back: `control of this browser was handed back at 01:57 UTC;
        the page may have changed, so look at it before carrying on.`
      - `<who>` is the controllers' names, joined with `and`. `admin` and
        `open` read `a person`.
    - **Where it is added.** A FastMCP middleware, `mcp/control.py`, on every
      `tools/call`. It reads the workspace the edge names, as `clients.caller`
      does. After the call it asks the tunnels for the notice, and adds the
      notice as a last text block, or as a last sentence on a failed call's
      error. An unnamed caller gets none.
    - **Read at the call's end.** So a call in flight when a person takes
      over carries the notice on its own result. That is the next result.
    - **Handed back is said once per workspace**, to whichever result comes
      first. A new take clears a hand-back not yet said.
    - **HTTP results do not carry it.** Dr K asked for MCP results. An HTTP
      caller reads fields, not prose, and a field would join every
      capability's published response shape. If wanted, it is a follow-up.

## Research

Checked on 10-25 against the cluster's Grid: `4.48.0-20260905`, chart 0.59.1,
Chrome 152. The issue body has the full record. noVNC, FastMCP and uvicorn
were checked on 10-27 against their sources (rulings 21–29).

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
  - `type: module`, `exports: ./core/rfb.js`, no `main`, no dependencies;
  - API: `new RFB(target, urlOrChannel, {credentials, shared, …})`; a string
    is a URL, and anything else is a channel. The properties `viewOnly`,
    `scaleViewport` and `resizeSession` all default to false, and `shared`
    defaults to true. Methods: `sendKey(keysym, code, down)`, which does
    nothing in `viewOnly`, and `clipboardPasteFrom`. Events: `connect`,
    `disconnect` (`detail.clean`), `credentialsrequired` and
    `securityfailure`.
  - **What it sends.** It sends SetPixelFormat, SetEncodings and a full
    FramebufferUpdateRequest after ServerInit, then a request after every
    update. EnableContinuousUpdates and Fence only answer the server's own.
    It sends QEMU extended key events and SetDesktopSize only after the
    matching pseudo-encoding is accepted, and the second only with
    `resizeSession`. xvp is sent only from `machineShutdown`, `machineReboot`
    and `machineReset`. It never sends gii.
  - **Top-level await** in `core/util/browser.js` (ruling 28).
  - `keysymdef.lookup`: a code point in 0x20–0xff is its own keysym. A
    legacy table covers some others, and everything else is
    `0x01000000 | cp`.
- **DES in Python.** The stdlib has none.
  `cryptography.hazmat.decrepit.ciphers.algorithms.TripleDES` given `key * 3`
  is single DES: 64-bit keys are deprecated since 47.0.0, and the docs say to
  expand them yourself. `cryptography` already arrives with FastMCP's
  `JWTVerifier` (RS256, `http/auth.py`).
- **FastMCP 4.1** (ruling 26). It has no WebSocket route API, and
  `_additional_http_routes` is the seam. `run_http_async` sets uvicorn's
  `ws="websockets-sansio"`.
- **uvicorn** (ruling 27). The sansio implementation logs the target with its
  query on `uvicorn.error`.

## Design

### The shape

```
admin page ──GET /admin/workspaces/{key}/live──► admin door ─► {url, heartbeat, grace}
     │                                                          (signed, 60 s, binds `by`)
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
  newline of a mounted file. It is read as bytes.
- When the file is configured but unreadable, the viewer is refused with
  `4003 the VNC password file cannot be read`, and a WARNING names the path.
  It never falls back to None quietly.
- When no file is configured, only None is accepted upstream. A node that asks
  for a password fails with `this Grid asks for a VNC password and
  live.password_file is not set`.
- A password longer than 8 bytes is used for its first 8, as x11vnc does.
- `grace` must be at least 15. The heartbeat is fixed at 10 s, and the page
  learns `grace` from the mint answer, so the two cannot drift.

### Getting in

**`GET /admin/workspaces/{key}/live`** sits behind the admin door, like
everything else under `/admin`.

- It answers `{url, heartbeat: 10, grace}`.
- `url` is the socket's mounted path, signed. The signature binds three
  things:
  - the path `/admin/workspaces/{key}/live/socket`, with the key quoted, so
    one URL grants one workspace's view;
  - **the viewer**, the identity `admit()` returned (ruling 17), carried in
    the query as `by`;
  - the expiry.

  `by` is signed as ruling 30 says. It cannot be changed without breaking
  the signature, and no existing link's signature can open a socket: the
  paths differ.
- The TTL is 60 s, **exactly** (ruling 15). `links.sign` rounds every other
  link's expiry up to `EXPIRY_STEP` (600 s), so a file link is the same URL for
  a while and the browser cache hits. This link is never cached and grants a
  keyboard, so it is signed with an exact expiry, `now + 60`. A link signed
  61 s ago is refused. It is checked only when the socket connects. A view
  that is already open is not cut off when its link expires.
- A refusal is a 404 with a reason. The reasons are: `the live view is
  switched off`, `this workspace has no browser open`, and `this browser has
  no live view`, checked in that order. The tab is greyed in all three cases,
  so a 404 means the state changed in the meantime.
- On a server with no token, the URL is unsigned like `events_url`, and `by`
  is `open`.

**The socket route** (`/admin/workspaces/{key}/live/socket`) is the server's
first WebSocket route, mounted as ruling 26 says.

- With a token, it admits a link whose `exp`, `sig` and `by` verify, and its
  viewer is `by`. Anything else must pass the admin door, by header, and its
  viewer is the principal the door returns.
- **It accepts first and refuses by close code** *(agent's call)*. A browser
  sees a refused upgrade only as `1006`, so the page could not say why.
- After admitting, it reads the record once, in a thread: the Grid id,
  `ran.live_view` and `opened_at`. With a password file, it reads that too.
  Then it hands over to the tunnel.

### The tunnel (a plain module, `live/`)

No Starlette and no protocol imports. It is added to `test_boundaries`' plain
layers. It talks to both sides through one small interface: receive text or
binary, send binary or text, close with a code and reason. The route adapts
Starlette's WebSocket to that interface, `bidi/connection.py` adapts the hub's
socket, and the tests use a fake.

**Dial.**

- `bidi/connection.py`'s `_connect` becomes the public `dial(url, *,
  max_size)`: the one place a socket to the Grid is opened, pinged and closed.
  `test_only_the_bidi_client_holds_a_socket` is unchanged.
- The URL is `grid.url` with `http(s)` swapped for `ws(s)` and
  `/session/<id>/se/vnc` appended, as `Grid.bidi_url` builds its own. Any
  userinfo in `grid.url` goes along, and the URL is never logged.
- `max_size` is large enough for a framebuffer update (16 MiB, as BiDi uses).

**The handshake (rulings 11, 23, 25).** The upstream side is done first. If it
fails, the viewer is closed with a reason before the page is told it is in.

1. *Upstream.* Read the server's 12-byte version. Anything but 3.8 closes with
   `the Grid's VNC server speaks <version>; 3.8 is required`. Reply
   `RFB 003.008\n`. Read the security types. A count of 0 is followed by a
   reason, which is passed on.
   - **2 (VNC auth)** offered and a password configured: read the 16-byte
     challenge. Encrypt it DES-ECB with the password, zero-padded or cut to 8
     bytes, each byte's bits reversed (the VNC quirk). Send it. Read the u32
     SecurityResult, and on failure the reason string.
   - **1 (None)** only: take it, and read its SecurityResult.
   - Neither: close, naming what the node offered.
2. *Downstream.* Send `RFB 003.008\n`. Read the viewer's version. Offer one
   type, `[1]`. Read the choice. Send SecurityResult 0. Read the viewer's
   one-byte ClientInit, and send `1` upstream in its place.
3. *Pipe.* From the server to the viewer, bytes pass through as they come, and
   ServerInit is the first of them. From the viewer to the server, they pass
   through **the gate**.

WebSocket frames are not aligned with RFB messages on either side. Both
handshakes read from a byte buffer.

**The gate (rulings 16, 21, 22, 24).** The viewer's stream is parsed into
whole client messages. That is the only way to tell input apart, because noVNC
sends `FramebufferUpdateRequest`s continuously. Each message is forwarded or
dropped whole, according to the tunnel's mode:

| Type | Message | Length (bytes) | Watch | Control |
|---|---|---|---|---|
| 0 | SetPixelFormat | 20 | forward | forward |
| 2 | SetEncodings | 4 + 4n, n the u16 at offset 2 | forward, without ExtendedMouseButtons | same |
| 3 | FramebufferUpdateRequest | 10 | forward | forward |
| 150 | EnableContinuousUpdates | 10 | forward | forward |
| 248 | ClientFence | 9 + p, p the u8 at offset 8 | forward | forward |
| 4 | KeyEvent | 8 | **drop** | forward; **input** |
| 5 | PointerEvent | 6 | **drop** | forward; **input** |
| 6 | ClientCutText | 8 + \|len\|, len the s32 at offset 4; negative is the extended form | **drop** | forward; **input** |
| 255 | QEMU extended key event (subtype 0, the u8 at offset 1) | 12 | **drop** | forward; **input** |
| 250 | xvp | 4 | drop | **drop** |
| 251 | SetDesktopSize | 8 + 16n, n the u8 at offset 6 | drop | **drop** |
| 255 with another subtype, or any other type | | | close `4005 unknown VNC message` | same |

- *Agent's call:* the gate is an **allowlist**. Watch forwards only the five
  rows that ask for pictures. An unknown type closes the tunnel, because the
  parser could no longer find message boundaries, and guessing would forward
  input in Watch.
- 250 and 251 are never forwarded. Nothing in the UI sends them, and a resize
  changes the screen the agent's screenshots see.
- A message whose declared length passes 1 MiB closes `4007` (ruling 24).
- SetEncodings goes out with every `ExtendedMouseButtons` entry removed and
  its count fixed (ruling 22).
- *Agent's call:* the gate is the tunnel's only way to forward the viewer's
  bytes. The next round gates a viewer by refusing or revoking its Control,
  and no other change is needed.

**Control messages: text frames on the same socket.** The page sends JSON as
text and noVNC sends binary, so the two never mix.

| From | Frame | Effect |
|---|---|---|
| page | `{"type":"presence"}` | resets the grace timer |
| page | `{"type":"mode","mode":"watch"\|"control"}` | asks for a mode |
| proxy | `{"type":"mode","mode":…}` | the mode now in force; sent once on accept, and after every ask |

- A tunnel starts in **Watch**, because the tab opens on Watch (`design/live.md`).
- The proxy's answer is the truth, and the toggle shows it. In the next
  round, a refused Control is an answer of `watch`, so the page needs no
  change. The tunnel takes a `may_control` check for that, which today
  always says yes.
- A mode change applies from the next whole client message.
- A text frame that is not one of these, or is longer than 1 KiB, closes
  `4006 bad control message`.
- Text from the page may arrive at any time, including during the handshake.

**Presence and teardown (rulings 7, 13, 14).** Each tunnel has one timer, of
length `live.grace`. It starts at accept. It is reset by a presence frame, and
by every *input* message forwarded in Control. These end a tunnel, each with a
close code the page shows (codes are the agent's call):

| Cause | Code | Reason (≤ 123 bytes) |
|---|---|---|
| the grace ran out | 4000 | `nobody was watching` |
| `session.ended` for this Grid id (`end_browser`, the admin's End, a reopen, `gone`/`lost`) | 4001 | `the browser ended` |
| the hub's socket closed, or could not be opened | 4002 | `the Grid closed the live view` |
| the handshake or the password failed | 4003 | what the node said, or the password reason above |
| the Grid's VNC server did not finish its handshake within the deadline (15 s, both handshakes together) | 4002 | `the Grid's VNC server did not answer` |
| the viewer did not finish its handshake within that deadline | 4003 | `the viewer did not finish the VNC handshake` |
| refused at connect: switched off, no browser, no live view | 4004 | the reason |
| refused at connect: unsigned, altered or expired, and no admin header | 4401 | `unauthorized`, or `this live view link has expired: open the tab again` |
| an unknown VNC message | 4005 | `unknown VNC message` |
| a bad control message | 4006 | `bad control message` |
| a VNC message over 1 MiB | 4007 | `VNC message too large` |
| the server is stopping | 1001 (ours), 1012 (uvicorn's) | `the server is stopping` |
| the viewer closed (any code but 1012) | — | both sides close; nothing to tell; the audit says `the viewer closed` |

- One bus subscriber, `live`, maps a Grid id to its open tunnels and closes
  them on `session.ended`.
- The same registry knows each workspace's controllers (ruling 35). A
  tunnel tells it when its mode changes. A tunnel that ends leaves Control.
  The registry is what the paste endpoint and the MCP notice ask.
- A tunnel is registered before it dials. A browser that ends during the
  handshake closes it with 4001.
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

### The audit line (rulings 17, 20)

The `kubed.selenium_flow.live` logger, at INFO, writes one line per event:

```
live: drk opened the live view of w1 (session started 2026-10-27T14:02:11Z) in watch
live: drk switched to control in w1 (session started 2026-10-27T14:02:11Z)
live: drk left the live view of w1 (session started 2026-10-27T14:02:11Z) after 12m04s in watch: nobody was watching
```

- `<who>` is `admin` for the server token, the OIDC principal's
  `preferred_username` (else `sub`, else `oidc`), or `open` on a server with
  no token. Over the signed link it is the `by` the mint endpoint signed.
  Control characters become `?`, and it is cut to 64 characters, at mint.
- The duration reads `45s`, `12m04s` or `1h02m`.
- A refused connect is a WARNING line naming who, if known, and why: an
  expired link, a bad signature, a failed password. A tunnel that ends before
  both handshakes are done is refused too, with its reason, and has no
  `left` line:
  `live: refused drk the live view of w1: the browser ended`.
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
  and nothing else. The Live pane `import()`s it from the page's own base
  (`/* @vite-ignore */`) on the tab's first open. If the import fails, the
  pane shows the unavailable state. The file keeps noVNC's MPL-2.0 notice and
  source link, as a `/*!` banner. Beside it, the live build writes
  `live.js.LICENSE.txt` (Dr K, 10-27): noVNC's `LICENSE.txt`, `AUTHORS`, the
  MPL-2.0 text, pako's MIT licence and des.js's notices, read from the
  installed package, so the wheel ships them.
- **The socket.** The pane opens the WebSocket itself and gives noVNC a
  *channel* (ruling 29): a small wrapper that passes binary frames to noVNC
  and keeps text frames for the pane. noVNC never sees a text frame.
- **noVNC options.** `scaleViewport: true`, `resizeSession: false`, and
  `viewOnly` mirroring the mode the proxy last answered. That is a courtesy
  only: ruling 16 is the gate.
- **Presence.** Every `heartbeat` seconds while `document.visibilityState ===
  'visible'`. On `visibilitychange` to visible, one is sent at once. A hidden
  tab sends none.
- **Watch | Control** sends a mode frame and moves the toggle when the proxy
  answers. Control adds the 2 px accent outline.
- **Paste** (📋) is enabled only in Control (ruling 16).
  - Send posts the text to `…/live/paste` (ruling 34) and stays in Control.
  - A refusal is shown in the popover, in the server's words.
  - In Watch the button is greyed, with a tooltip saying so.
  - *Agent's call:* this departs from `design/live.md`'s "Send switches to
    Control", because ruling 16 makes paste Control only.
- **Fullscreen** uses the Fullscreen API on the pane, styled like the
  recording lightbox. Esc and Close both exit.
- **States.**
  - `connecting` lasts until noVNC's `connect` event.
  - `disconnected` follows any close. Its tooltip is the close reason, beside
    a `Reconnect` that mints a new link. There is no auto-reconnect (ruling
    15).
- **Unavailable** (ruling 19). One function, `liveUnavailable(row,
  liveEnabled)`, returns the tooltip text or null, and #86 adds the headless
  branch to it. Today's reasons, in order: `no live view · switched off`
  (`live_enabled` false, ruling 32), `no live view · no browser`, and `no
  live view · this Grid has no VNC` (`ran.live_view` not true).
- **The renames** (rulings 18, 33), from `design/live.md`:
  - the browser pill `live` / `idle` becomes `open` / `idle`, in the
    masthead, the list and the MCP App's workspace view;
  - the list's badge becomes a bare dot, with words only when degraded;
  - `Captured | ● Stream`, and `Stream · N messages`;
  - the heading `Live workspaces` becomes `Workspaces`.

### Bundle and CI (ruling 9)

- `ui/package.json`: `@novnc/novnc` pinned at `1.7.0` in `dependencies`.
  `build` and `dev` gain `vite build --mode live`.
- `ui/vite.config.ts`: the `live` surface, which has no shell and no CSS. Its
  `publicDir` is false.
- `ui/scripts/size.mjs`: `admin` 55 KB, noted like the 45 → 50 raise ("admin
  raised 50 -> 55 KB: carries #83's Live tab"), and `live` 64 KB, measured on
  `live.js` alone.
- `.github/workflows/ui.yml`: *Six Files* becomes *Seven Files*, with
  `live.js` in the expected list and its MPL-2.0 banner checked; it becomes
  *Eight Files* with `live.js.LICENSE.txt` (Dr K commits it). The *Bundle
  Guard* stays over every file.
- **The route** `GET {prefix}/live.js` is unauthenticated and serves one fixed
  file with no path parameter. It answers `text/javascript`,
  `Cache-Control: no-cache` and an ETag, with 304 on a match, like the page.
  It is a 404 when the build has no `live.js`.
  - `page.py`'s `ui_built` and `_stamp` know only html, css and js per
    surface, so this gets its own small read and ETag.
  - `tests/golden/admin-routes.json` gains the route, the mint and the socket.
- `pyproject.toml` declares `cryptography>=43` (where `decrepit` arrived),
  with the usual comment: imported directly, arrives with FastMCP.

### The Grid side, and the ingress

These are the Grid repo's, and selenium-flow does not depend on the order they
land in:

- the ESO generator and Secret;
- the chart's `secrets.create: false` and `secrets.nameOverride`;
- the Secret mounted into selenium-flow's pod, with `LIVE_PASSWORD_FILE` set;
- the ingress refusing `/session/*/se/vnc`.

Until the Secret is mounted, the nodes ask for `secret` and selenium-flow has
no file, so the Live tab closes with ruling 8's reason. A Secret holding
`secret`, mounted the same way, bridges the gap.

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
- Mouse buttons 8 and up (ruling 22).
- Reliable non-ASCII typing through the view itself (ruling 31). Paste is
  the way to enter such text.
- The control notice on HTTP results (ruling 35), and in
  `workspace://current`.
- Pasting while the agent has a frame selected (ruling 34).
- At `LOG_LEVEL=debug`, the `websockets` library, which uvicorn hands its
  `uvicorn.error` logger, logs a socket's request line and every header. The
  socket link's workspace, `sig`, `exp` and `by` are in that line, and the
  access-log filter (ruling 27) does not rewrite it. Debug logging already
  exposes request headers, so this is a known limit, not a leak at the INFO
  level the server runs at.

## Tests and checks

**Unit tests, `live/`, against a fake viewer and a fake upstream:**

- **The handshake:**
  - VNC auth, against a known DES vector;
  - None only (`SE_VNC_NO_PASSWORD`);
  - a wrong password, with its reason passed on;
  - a node asking for a password when none is configured;
  - a security count of 0, with its reason;
  - a non-3.8 server, and a non-3.8 viewer;
  - ClientInit `0` from the viewer sent upstream as `1`;
  - every handshake read split across frames.
- **The gate:**
  - every row of the table, in both modes;
  - messages split and coalesced across frames;
  - an unknown type, and a QEMU subtype other than 0, closing the tunnel;
  - ExtendedMouseButtons removed from SetEncodings;
  - a pointer event with the mask's top bit set, followed by a
    SetDesktopSize, in Control: the pointer is forwarded and the
    SetDesktopSize is still dropped;
  - a 2 GiB ClientCutText header closing 4007 without buffering;
  - a mode switch applying from the next message;
  - proof that Watch forwards no input byte when the "page" sends key and
    pointer events anyway.
- **Presence:**
  - the grace expiring;
  - presence and Control input resetting it, and Watch input not resetting
    it;
  - the `touch` throttle.
- **Teardown:** each cause in the table, with both sockets closed and the
  right code, including `session.ended` during the handshake.
- **The audit:** each line's shape, the session label, the duration, and the
  never-logged test.

**Elsewhere:**

- the mint endpoint: the admin door, the three 404s, the signed `by`, and an
  expired or altered link refused at the socket;
- **paste** (ruling 34):
  - typed at the focused element, without clearing;
  - one trailing `\n` or `\r\n` dropped before the cap, and only one; newlines
    inside typed; a lone `\r` kept; a lone newline types nothing;
  - through a focused iframe and an open shadow root, back at the top
    document after;
  - refused when the viewer is not in Control, when the agent is in a frame,
    when nothing is focused, and with no browser, which is never reopened;
  - waiting for a call in flight;
  - the audit counting, never quoting;
- **the control notice, through the real tool path** (ruling 35):
  - a controlled workspace's tool result carries it, on success and on error;
  - a released one says so once, and then nothing;
  - another workspace's results carry nothing;
  - a restart, which is a fresh registry, carries nothing;
- `links`: a bound signature differs from an unbound one, and changing `by`
  breaks it;
- the socket mounted through `mcp.http_app()`, under a prefix too;
- `access_log`: a uvicorn WebSocket line keeps no query and no workspace;
- config: load, `grace` below 15 refused;
- the `live.js` route: 200, 304 and 404;
- `test_boundaries`: `live/` plain; the `websockets` and Grid-id guards
  unchanged.
- **UI (vitest):**
  - the dynamic import mocked;
  - the channel wrapper keeping text frames from noVNC;
  - presence on `visibilitychange`;
  - the toggle following the proxy's answer;
  - paste disabled in Watch, and posting to the endpoint in Control;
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
- the audit line, and what it never contains;
- paste is WebDriver's, at the focused element, and why (ruling 31's
  measurement);
- a person in Control is told to the agent on every MCP result, and the
  state is process memory.

**The skill's `references/WORKSPACES.md`** gains one paragraph, for a model:
- what the control notice means: someone is at the keyboard, so stop and ask
  the user before acting;
- what the hand-back means: look at the page again before carrying on.

## Open

Nothing. Open 1 is ruling 20. Open 2 is ruling 31, which was measured, and
ruling 34. Open 3 is rulings 21–29.

## Where the code is (checked on `issue-83`, 2026-10-27)

- `core/actions.py:160`: `ran.live_view` from `se:vncEnabled`.
  `workspace/store.py:114` (`opened_at`), `145, 309`: `ran` on the record.
- `core/browser.py:303`: `Grid.bidi_url`, which `vnc_url` sits beside.
  `core/browser.py:386`: `Grid.sessions()` reads `se:vnc` for display only.
- `bidi/connection.py:108`: `_connect`, which becomes `dial()`; `:284` takes it
  as `Connection`'s seam. `PING_INTERVAL` (53) says that a ping is not
  activity.
- `http/links.py`: `sign`, `signature`, `refusal`, `DEFAULT_TTL`,
  `EXPIRY_STEP`.
- `http/answer.py:139`: `stream_door`. `http/auth.py:260`: `AdminDoor.admit`,
  which returns the `Principal`.
- `http/admin/workspaces.py`:
  - 370: `workspaces_payload`, which gains `live_enabled`;
  - 577: `admin_workspaces`, which mints `events_url`;
  - 598: `/admin/events`;
  - 501–569: the per-workspace payload.
- `http/admin/capture.py`: `tail_path`, the per-workspace signed path to copy.
- `http/admin/page.py`: `_build` (it inlines), `ui_built`, `_stamp`, `_matches`,
  `mount`.
- `http/access_log.py`: `RouteTemplates`, `quiet`.
- `principal.py`: `Principal`, `opener()`, `ADMIN`.
- `core/actions.py`:
  - 1036: `write`, whose `element.send_keys` path paste reuses;
  - 1086: `press_key`, whose no-selector path sends to `<body>`;
  - `FRAME_ELEMENTS`.
- `workspace/workspaces.py`:
  - 464: `browser`, which never reopens;
  - 658: `act`, the call bookkeeping paste copies;
  - 720: `settle`.
- `mcp/failures.py`: `Explained`, the middleware pattern the notice follows.
  `server.py:344–346` is where middleware is added.
- `monitor/monitor.py:307`: `touch`. `monitor/events.py`: `subscribe`,
  `SessionEnded`.
- `server.py`: the lifespan (229), `admin.register` (361), the bus
  subscriptions (193, 383).
- `config.py`: the `Section` subclasses; `CaptureSettings` (265) is the model.
- `secrets.py:724`: the existing audit-line style.
- `tests/test_boundaries.py`:
  - 65, 83, 244: the plain-layer lists;
  - 374: the `websockets` guard;
  - 472: the Grid-id log guard.
- `tests/test_admin_routes.py:26` reads `route.methods`, which a
  `WebSocketRoute` has not.
- `ui/vite.config.ts`, `ui/scripts/size.mjs`, `ui/package.json`,
  `.github/workflows/ui.yml` (*Six Files*), `tests/golden/admin-routes.json`.
- UI for the renames: `ui/src/lib/WorkspaceSummary.svelte:17`,
  `ui/src/lib/WorkspaceList.svelte:19`, `ui/src/lib/views/ContextView.svelte:14`,
  `ui/src/admin/WorkspacesView.svelte:11–12`, `ui/src/admin/live.svelte.ts:52`,
  `ui/src/admin/CaptureToolbar.svelte:26` (Console and Network share it) and
  `ui/src/admin/capture.svelte.ts:93` (the footer). The tabs are in
  `ui/src/admin/WorkspaceDetail.svelte:314–324` and `router.svelte.ts`.
