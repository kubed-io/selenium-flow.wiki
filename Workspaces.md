# Workspaces

Name your workspace, and the browser that belongs to that name is yours. The exact rules are in the
[workspaces spec](https://github.com/kubed-io/selenium-flow/wiki/workspaces-and-sessions).

Two words, two things:

- A **workspace** is what you name: the box that lasts. It holds your flows, your files, your saved
  site data, where you have been, and the settings your browser opens with. It is never deleted, only
  forgotten after `WORKSPACE_TTL` of disuse.
- A **session** is the live browser open in a workspace, at most one at a time.
  [`open_session`](open_session) starts it. [`end_browser`](end_browser), an operator's End, or the
  Grid reaping an idle browser ends it. A workspace with no session open is an ordinary state.

## Name it

No tool, endpoint or result takes or carries a session id. You say who you are and the server hands
you the browser that name is holding.

| How to name it | Looks like | Use it when |
|---|---|---|
| a URL parameter | `…/mcp?workspace=research-bot` | the usual case: one credential, each caller named in its own URL |
| a header | `Sf-Workspace: research-bot` | an operator pins one workspace to one credential |
| a Claude.ai connector | a static request header `X-Workspace: research-bot` | the connector can only send allowlisted header names. Everyone in the organisation shares that one workspace and browser |
| stdio | nothing to do | one process serves one client, named `stdio` |

Sending a header and `?workspace=` together is a 400, and so is sending neither to anything that
touches a browser. The one exception is the flow library, which an unnamed caller reads from the
shared `global` library. A name is letters, digits, dots, dashes and underscores, starting with a
letter or digit, 64 characters at most, because it is also the directory your flows and files live
in. `stdio` and `global` are reserved.

n8n opens a new MCP transport for every tool call, so name the workspace in the URL; see
[Installing](Installing).

A workspace name is an address, not a secret. The bearer token, or a JWT from your identity provider,
is the credential, and anyone holding one who knows your workspace's name can drive your browser.

## `open_session` comes first

Nothing opens a browser implicitly, because `open_session` is the only place the window size and the
timeouts can be chosen. Call it again later with the same name, after a reconnect, a client restart or
a week, and you are back on the same browser at the same page.

## Where am I?

`workspace://current` reports the workspace name, the browser it runs, the page it is on, whether a
session is open (`live`), whether you are inside a frame and the window size. Reading it never opens a
browser. A client that cannot read MCP resources uses `read_resource(uri="workspace://current")`, and
over HTTP it is `GET /browser`.

## When the browser goes away

The Grid reaps idle browsers on its own timeout. The next call reopens one with the same settings,
including which browser it was, at the page the last one was on, and its result says so once in
`reopened`. Your saved site data comes back with it.

A browser that fails to answer is not necessarily gone. One blocked by a dialog is alive: answer it
with [`dialog`](dialog). Only a Grid that says the session is invalid counts as reaped, because a
wrong "alive" shows up as an error on the next call while a wrong "dead" abandons a working browser
and leaks its slot.

A workspace outlives its sessions, so after the Grid reaps one or an operator ends one, `live` is
false and the recovery is the same one call:

```
open_session()      # back where you were, with the settings you chose
```

## How long things last

| | Set by | Default |
|---|---|---|
| a browser's idle life on the Grid | `SE_NODE_SESSION_TIMEOUT` | 300 s |
| a browser kept alive after your last call | `session.keep_alive` | 900 s |
| a workspace remembered | `WORKSPACE_TTL`, slid forward on every call | 86400 s |
| where workspaces are remembered | `WORKSPACE_STORE`: `memory`, or `redis` to share it | `memory` |

## Always close

[`end_browser`](end_browser) frees the slot, and slots are scarce: the Grid runs a handful of browsers
and an abandoned one holds its place until it is reaped. Close on failure paths too. It ends the
session and never the workspace. If you are mid-task and the caller may come back, leaving the browser
open is the right call, with the cost of holding capacity.
