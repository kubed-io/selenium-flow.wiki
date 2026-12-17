# Workspaces

On this page you learn what a workspace and a session are, how to name yours, and what comes back
when a browser goes away. The short version: name your workspace, and the browser that belongs to
that name is yours. The [workspaces spec][workspaces-spec] has the exact rules.

- A workspace is what you name, and it lasts. It holds your [flows](Flows), your [files](Files),
  your [saved site data](save_site_data), where you have been, and the settings your browser opens
  with. It is never deleted, only forgotten after `WORKSPACE_TTL` of disuse.
- A session is a live browser open in a workspace. A workspace holds a list of them: yours is named
  after you, and the first is its main one, which is only its place in the list.
  [`open_session`](open_session) starts or joins yours. [`end_browser`](end_browser), the admin's
  End *name* ([Administration](Administration#ending-a-browser-by-hand)), or the Grid reaping an
  idle browser ends it. A workspace with no session open is an ordinary state.

## Name it

No tool, endpoint or result takes or carries a session id. You say who you are and the server hands
you the browser that name is holding.

| How to name it | Looks like | Use it when |
|---|---|---|
| a URL parameter | `…/mcp?workspace=research-bot` | the usual case: one credential, each caller named in its own URL |
| a header | `Sf-Workspace: research-bot` | an operator pins one workspace to one credential |
| a Claude.ai connector | a static request header `X-Workspace: research-bot` | the connector can send only allowlisted header names. Everyone in the organisation shares that one workspace, and a browser only when they share a subject |
| stdio | nothing to do | one process serves one client, named `stdio` |

Sending a header and `?workspace=` together is a 400, and so is sending neither to anything that
touches a browser. The one exception is the flow library, which an unnamed caller reads from the
shared `global` library. A name is letters, digits, dots, dashes and underscores, starting with a
letter or digit, 64 characters at most, because it is also the directory your flows and files live
in. `stdio` and `global` are reserved.

[n8n][] opens a new [MCP][] transport for every tool call, so name the workspace in the URL;
[Installing](Installing#n8n) shows how.

A workspace name is an address, not a secret. The bearer token, or a JWT from your identity provider,
is the credential. Anyone with your subject who knows your workspace's name can drive your browser,
and every holder of the server's bearer token has the same one, `admin`. A caller with another
subject gets a 403 on your session: it can open its own beside yours, and shares the workspace's
files, flows and history.

[`workspace://current`](current_workspace) lists the session's `tabs`, each with its id, URL and title; a popup a page opens
becomes the current tab by itself.

## More than one session

Pass `session="tester"` to `open_session` and the workspace gets a second browser, empty, with its own
sign-ins. Every call that acts on it passes the same `session`, or a connection pins it with
`?session=tester` or an `Sf-Session` header. A call that names no session acts in your own. Any
session but the first is forgotten `session.sub_ttl` (an hour) after its last use. The workspace's
files, flows, config and history are shared by every session.

A session another subject opened answers 403, "that session is held by another caller". A subagent
on its main agent's connection shares the main agent's session or names its own. Callers with the
same subject share a session and take turns.

## Open a session first

No call opens a first browser for you, because [`open_session`](open_session) is the only place to choose the window
size and the timeouts. Call it again later with the same name, after a reconnect or a client
restart, and you are back on the same browser at the same page. Calling it while your browser is live
joins it and ends nothing; `fresh=true` starts a clean one.

## Where am I?

`workspace://current` reports the workspace name, the browser it runs, the page it is on, whether a
session is open (`live`), whether you are inside a frame and the window size. Reading it never opens a
browser. A client that cannot read MCP resources uses `read_resource(uri="workspace://current")`, and
over HTTP it is `GET /browser`.

## When the browser goes away

The Grid reaps idle browsers on its own timeout, and the admin can end one. The workspace keeps
the page and the settings, and `live` turns false. The next call reopens a browser with the same
settings, including which browser it was, at the page the last one was on, and its result says so
once in `reopened`. Your saved site data comes back with it. To recover without another action:

```
open_session()      # back where you were, with the settings you chose
```

A browser that fails to answer may still be alive. One blocked by a dialog is: answer it with
[`dialog`](dialog). The server counts a browser as reaped only when the Grid says the session is
invalid, since a working browser wrongly given up for dead would leak its slot.

## How long things last

| | Set by | Default |
|---|---|---|
| a browser's idle life on the Grid | `SE_NODE_SESSION_TIMEOUT` | 300 s |
| a browser kept alive after your last call | [`session.keep_alive`](Configuration#keeping-a-browser-alive) | 900 s |
| a workspace remembered | `WORKSPACE_TTL`, slid forward on every call | 86400 s |
| where workspaces are remembered | `STORE_ENGINE`: `memory`, or `redis` to share it | `memory` |

The keep-alive runs first and the Grid's timeout after it, so an untouched browser lasts up to both
together after its last call.

## Always close

[`end_browser`](end_browser) frees the slot. The Grid runs a handful of browsers, and an abandoned
one holds its place until it is reaped. Close on failure paths too. It ends the session and never
the workspace. If you are mid-task and the caller may come back, leaving the browser open is fine, at
the cost of holding a slot.

To watch a browser while it works, see [Live view](Live-View).

---

See also: [Installing](Installing#the-url-and-what-you-can-put-on-it) for naming it on the URL ·
[Configuration](Configuration) for the lifetimes · [Live view](Live-View) · [Files](Files) for what
a workspace keeps

[MCP]: https://modelcontextprotocol.io/
[n8n]: https://n8n.io/
[workspaces-spec]: https://github.com/kubed-io/selenium-flow/wiki/workspaces-and-sessions
