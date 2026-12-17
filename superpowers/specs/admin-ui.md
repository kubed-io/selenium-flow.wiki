# Admin UI

The admin page is how a person watches and tidies what agents do. It lists the workspaces, opens
one, and shows its browser, files, flows, site data, history, capture and live screen. It is a
Svelte 5 app under `ui/`, built into one script and one stylesheet that the server inlines into a
page it serves at its own root. This file holds how the page is built and served, how it signs in,
how it stays current, the conventions every tab follows, and the design it is drawn from. What each
tab's routes do is in the area files named below.

## Use cases

- A person opens the server's URL, signs in with the token or the issuer, and sees every workspace
  with its browser state.
- A person opens a workspace, watches its browser, takes a screenshot out of Files, ends the
  browser, or edits a saved flow.
- A person leaves the page open and sees a browser appear, a file land or a recording finish
  without reloading.

## Neighbours

**UI-1.** The sign-in checks and the admin door are in [auth-and-roles.md](auth-and-roles.md). The routes
behind each tab are in:

- [workspaces-and-sessions.md](workspaces-and-sessions.md): End and the record;
- [workspace-files.md](workspace-files.md): Files;
- [saved-flows.md](saved-flows.md): Flows (FLOW-45 to FLOW-47);
- [site-data.md](site-data.md): Site data and History;
- [capture.md](capture.md): Console and Network;
- [live-view-and-control.md](live-view-and-control.md): Live;
- [secrets-and-scope.md](secrets-and-scope.md): Secrets;
- [config.md](config.md): Settings.

The tool that draws a resource in the MCP App is in [surfaces.md](surfaces.md). This file does not
restate them.

## How it is built

**UI-2.** The source is `ui/`: Svelte 5, TypeScript, Vite. Its runtime dependencies are `marked` (the app's
document view), noVNC (the live view) and `@modelcontextprotocol/ext-apps` (the MCP App). It holds
no router or state library: routing is a small module of its own and shared state is classes using
Svelte runes.

**UI-3.** `npm --prefix ui run build` makes three bundles into `kubed/selenium_flow/http/static/`,
which is gitignored and never committed. The files have fixed names:

| Surface | Files | Loaded |
|---|---|---|
| `admin` | `admin.html`, `admin.js`, `admin.css` | inlined into the page |
| `app` | `app.html`, `app.js`, `app.css` | inlined into the MCP App shell |
| `live` | `live.js`, `live.js.LICENSE.txt` | fetched by the page when the Live tab opens |

**UI-4.** The `admin` and `app` builds each produce one script and one stylesheet with no shared
chunk, because the server inlines them. `live.js` is separate so the page loads without noVNC. The
admin build alone copies the two shells from `ui/public/`. `npm run build` empties the output
folder first.

**UI-6.** A surface is built when all three of `<name>.html`, `.css` and `.js` exist. The server logs one
INFO line at start when the admin surface is not built.

## How it is served

**UI-7.** `GET <mount>/` answers the page with no credential, since it is the sign-in form and
every datum it shows is fetched with a credential afterwards. `GET <mount>/admin` answers a 301 to
`./`, so the page has one address.

**UI-8.** The server builds the page from `admin.html` once per set of substitutions and per version of
the three files (their mtime and size). It removes the shell's own HTML comments, inlines the
stylesheet and script, and fills three placeholders, which land as `data-mount`, `data-console` and
`data-oidc` on the root element and are read once at boot:

- `__MOUNT__`, the mount prefix;
- `__CONSOLE__`, `grid.console_url` (default `/`);
- `__OIDC__` (AUTH-33).

Substitutions are HTML escaped, nothing inside the bundle is substituted, and a literal `</script`
in the script is escaped.

**UI-10.** The page is sent with `Cache-Control: no-cache` and a strong `ETag` of the built HTML. A
request whose `If-None-Match` names it gets a 304. A rebuilt UI is served on the next load.

**UI-11.** The page is sent with the headers AUTH-33 lists: `Content-Security-Policy: frame-ancestors`,
`X-Content-Type-Options` and `Referrer-Policy`. The placeholder page of UI-13 carries the same.

**UI-12.** `GET <mount>/live.js` serves the live bundle with no credential, `no-cache`, an `ETag`
and `text/javascript`, and a 304 on a matching `If-None-Match`. Without a build it is a 404 with
an `error`.

**UI-13.** When the admin surface is not built, `GET <mount>/` answers 200 with a page whose title
and only heading are `Selenium Flow`. The rest of the server is unaffected.

**UI-14.** When the app surface is not built, the MCP App is not registered and the file tools and
`show` behave as with `mcp.apps` off: they return their data.

**UI-15.** The page works at a root mount and behind an ingress that strips a prefix. Its base is its own
path with trailing slashes removed. Server-issued URLs already carry the mount, so the app
resolves them against that path with the mount taken off.

## The page

**UI-16.** The page is one header (the name `selenium-flow` and, once signed in, Sign out) over one of two
things: the sign-in card or the signed-in page.

**UI-17.** The signed-in page has four top tabs: Workspaces, Secrets, Settings and Grid console. The
Grid console tab is hidden when `grid.console_url` resolves to the page itself, and then no frame is
made, since framing the page nests it without end. Otherwise the console frame is mounted once and
hidden when another tab is up, so switching tabs does not reload the Grid's console.

**UI-18.** Routes are the address's hash, so no route reaches the server. The hash is read at boot
and on every `hashchange`:

| Hash | View |
|---|---|
| `#/` and anything unknown | the workspace list |
| `#/console`, `#/secrets`, `#/settings` | that top tab |
| `#/workspaces/<key>` | a workspace, on Session |
| `#/workspaces/<key>/<tab>` | a workspace tab: `session`, `files`, `flows`, `secrets`, `site-data`, `history`, `console`, `network` or `live` |
| `#/workspaces/<key>/flows/<name>` | Flows with that flow open |
| `#/workspaces/<key>/site-data/<host>` | Site data with that host open |
| `#/workspaces/<key>/network/<id>` | Network with that request open |
| any workspace hash, then `?session=<name>` | the picked session; absent opens on the head, and every request names it (UI-80) |

An unknown tab reads as Session. A key or segment that does not decode reads as the list.

**UI-19.** Opening a workspace builds its detail view afresh and destroys the previous one, with its loads,
lightbox and modal. Nothing started for one workspace can land on another's screen.

## Signing in

**UI-20.** The card shows a password field `MCP token`, an Enter button, and, when `data-oidc` is set, a
Sign in with OIDC button below. A refused token shows `That token was refused.`; any other message
the app has to say shows in the same place.

**UI-21.** The token's life on the page, its probe and `sessionStorage['sf-token']` are AUTH-34. The token
is never written to `localStorage`.

**UI-22.** Every call sends the credential as a bearer. A 401 on a token sign-in signs out (AUTH-34), and
Sign out is AUTH-44. The OIDC steps (PKCE, the reply checks, renewal, the messages) are AUTH-35 to
AUTH-43.

## The workspace list

**UI-24.** The list heads with `Workspaces` and a connection indicator (UI-33), and shows
`Loading…` until the first answer, the error text when the load failed, and `No workspaces yet.`
when there are none.

**UI-25.** Each workspace is one card, in the server's order (most recently used first), and a click
anywhere on it opens the workspace. A card shows:

- the name pill: the workspace's name, else its owner, else `workspace`;
- a state pill (UI-83): `<n> open`, `idle`, `no sessions`, or `unknown` when the Grid could not be
  listed; a `dormant` pill in its place on a dormant workspace;
- a capture pill when capture was asked for: `● capture` while entries are arriving, `capture
  paused` otherwise; a dormant card has none;
- a meta line: browser and version, counts per file kind (zero counts left out), the age of the
  start, the node, and `by <opener>` (`token` or the OIDC username), then what keeps the workspace
  (UI-74);
- the last page's URL;
- its sessions (UI-83); a dormant card lists none.

The meta line and the last page are the head's. A dormant card is drawn at half strength and a click
on it still only opens the workspace (UI-84).

**UI-26.** A workspace opens on its masthead (UI-79) and a row of tabs. The masthead is blank until
the workspace's row arrives.

**UI-27.** The detail view has a Back button to the list and, opposite it, `End <name>` (UI-82),
disabled unless the picked session's browser is attached. It asks through the browser's `confirm`,
naming the session, then sends `DELETE /admin/workspaces/{key}/session?session=<name>`, always
named (WS-17). The session and its context stay. A failure alerts
`Could not end the browser: <error>`. A success closes the overlays about the browser's downloads
and reloads Files and Flows. `End all` joins it once the list holds two sessions: a confirmation
lists each session by name (`<name> · <browser>`, or `<name> · idle, no browser`) and sends
`POST /admin/workspaces/{key}/end-all`, which ends every session's browser and keeps every record.
Clear downloads is per session: each session's group has its own Clear, enabled only while that
session's browser is live, whose confirmation names the session and lists that session's files.

## A workspace's tabs

**UI-28.** The tabs, in order (UI-79), each routed by UI-18, with a divider after Site data. Secrets is a
workspace tab like Files and Flows and does not follow the session chips:

| Tab | What it is for | Count | Routes and rules |
|---|---|---|---|
| Session | What the session asks for, what the Grid gave, and every capability the last open sent | none | the session's own row (UI-33) |
| Live | The browser's screen | none | [live-view-and-control.md](live-view-and-control.md) |
| Console | The page's console | entries | [capture.md](capture.md) |
| Network | The page's requests | requests | [capture.md](capture.md) |
| Site data | What is saved per host | hosts | [site-data.md](site-data.md) |
| Files | Downloads, Screenshots, Recordings and Files | files in the row | [workspace-files.md](workspace-files.md) |
| Flows | The saved flows and the open one | flows, or `off` | [saved-flows.md](saved-flows.md) |
| Secrets | The secrets the workspace's agent can type, its own then the global ones | secrets | UI-88 |
| History | Where the workspace has been | hosts | [site-data.md](site-data.md) |
| Config | The workspace's config | none | UI-71 |

**UI-30.** Console and Network are disabled (`aria-disabled`, muted, with a title) when the row says
capture is off, and their pane then says `Capture is off for this workspace. Open the browser with
open_session(capture=true).` Live is disabled with a title that gives the first reason that holds,
in this order: `no live view · switched off`, `no live view · grid not answering`, `no live view ·
no browser`, `no live view · headless`, `no live view · this Grid has no VNC`.

**UI-31.** The Session tab shows the picked session's group, headed as UI-81 says, and, once a browser
has been opened, a Grid group, then a Capabilities section that starts closed. A fact with no value
is left out.

- The session's group: the browser asked for with its version (`latest` when none), the window, insecure, headless, record and capture
  (the last two only while a browser is up) and the session's last page, a link only when it starts
  `http://` or `https://`. Each setting a caller or the server chose carries a
  pill naming where it came from.
- The Grid group: the browser and version, the session id, the node, the start time, the idle
  timeout, and then `grid: not answering`, or `live view: yes/no`, or how the last session ended
  (`ended by the admin`, `ended by the caller`, `reaped after N s idle`, `gone from the Grid`).
- The Capabilities section lists each capability the last open sent with its source pills. A
  vendor block (`goog:chromeOptions`, `moz:firefoxOptions`) shows what it holds by count
  (`args 3 · prefs 6`), never its values. With none sent it says `Nothing sent yet: no browser has
  been opened in this workspace since this server kept it.`

**UI-32.** Which panes stay mounted: Session, Files, Flows, Secrets, Site data and History stay mounted and
are hidden when another tab is up, so a folded section stays folded. Live, Console and Network are
mounted only while shown, so leaving the tab closes a live socket or stream.

## How the page stays current

**UI-33.** The workspace list is pushed. `GET /admin/workspaces` answers the rows, `live_enabled`
and `events_url`, a signed path for the stream because `EventSource` cannot send a header (AUTH-29).
The page opens `events_url` once, resolved against the page's base, and applies every message as the
new list. The indicator is a dot while the stream is live, `connecting…` before it opens and
`reconnecting…` after an error.

The rows are workspaces only, never one session's record. Each carries `sessions`, every session
that still has a record in list order (WS-81), as `{name, main, live, browser, last_used,
site_data_rev}`: `main` on the head, `last_used` in epoch seconds or null before its first use. The
row's own session fields are the head's, for the list's card. Each row also carries `state`,
`last_used` and `kept_by` (WS-96), and `POST /admin/workspaces/{key}/open` makes a dormant workspace
active and answers its row (WS-97). `GET /admin/workspaces/{key}/session` answers one session's:
`{key, session, main}`, those fields and `last_used`, with `url` the session's page.

A route about one session names it with `?session=`: that one, end browser (`DELETE .../session`),
the live view and its paste, console, network and its request body, the tail, site data and the
downloads routes (FILE-43). With no `?session=` it is a 400, `name the session with ?session=`, and
does nothing: no route reads an absent name as the head. A name with no session is a 404 and a name
that cannot be a session's a 400. The workspace's routes take none: the list, the stream, files
other than downloads, flows, history, config, open and End all. The site data listing orders its
hosts by that session's own pages, and the History rows carry `session`, that of the latest visit.
`POST /admin/workspaces/{key}/end-all` ends every
session's browser in the workspace, keeps every record, and answers `{success, key, ended}`, the
number of browsers it ended.

**UI-34.** One server task, running only while a page is connected, wakes every 2 seconds and
computes the list only when a change was marked since its last computation started, or that
computation is 30 seconds old or could not read the Grid or the workspace store, or there is none. A
computation that could not read one of them is still sent. A call finishing on this server, on any
surface, marks a change. A session opening or ending and a recording filed discard the last
computation and wake the task at once. A route that changes what the list shows (End, Forget, Clear,
Keep, Delete, and a flow's save, move or delete) discards the last computation so the next one is
fresh. A change with no signal (a record expiring, the Grid reaping a browser nothing watches, a
file edited on disk, a flow saved or deleted, or a file kept, through the REST API) shows within 30
seconds plus a tick. A page that joins is sent the last computation at once when it is under a
second old, or nothing has marked it since and it is whole and under 30 seconds old, and otherwise
wakes the task. A page receives a message when the payload differs from its last. The stream sends a
`beat` event, with empty data, every 20 seconds from when it opens, whatever else it sends.

**UI-35.** A fallback runs every 30 seconds. A `beat`, like a message, counts as hearing from the
stream. When nothing has arrived for 45 seconds the indicator reads `polling`, the page refetches
`GET /admin/workspaces`, applies it, and reopens the stream on the freshly signed `events_url`,
because the signed URL expires.

**UI-37.** A pushed row carries revisions: `files_rev`, `flows_rev`, `site_data_rev` and `history_rev`. An
open workspace reloads a tab's data only when that tab's revision moved, so a push that changed
nothing for the tab costs nothing:

- Files reloads when `files_rev` changes.
- Flows reloads when `flows_rev` changes, which covers the workspace's flows and the shared ones.
- Secrets reloads when `config_rev` changes or the row's `temp_secrets` keep (UI-74) changes, and
  after its own add, move or delete (UI-88).
- Site data and History both reload when either revision changes, or any session's own
  `site_data_rev` does, since each reads the other and History counts every session's snapshot.

**UI-38.** When a push shows any session's `live` or `browser` changed, the page closes the
lightbox and any confirm that acts on downloads, blanks the Downloads grid, and reloads every
session's downloads. A different browser is a different download store. The picked session's own
row reloads when its entry's `live`, `browser`, `last_used` or `site_data_rev` moves.

**UI-40.** Loads for one panel overlap safely. Each new load aborts the one before it, only the newest
paints, and an awaiting caller can wait until the newest has settled. A load tied to a workspace is
aborted when its view is destroyed.

## Conventions every tab follows

**UI-42.** A tab that has loaded nothing says `Loading…`. A failed load shows the server's error
text (`error` of the response, else `request failed (<status>)`) where the data would be. A tab with
nothing to show says so in one sentence. The sentences:

| Where | Text |
|---|---|
| Workspaces | `No workspaces yet.` |
| Downloads | `No downloads.`, or `No browser — downloads go with it.` when none is attached |
| Screenshots, Recordings | `No screenshots yet.`, `No recordings yet.` |
| Files | `Nothing here yet — prints land here, and anything you keep.` |
| Flows | `Flows are off: this server was started with no DATA_DIR.`, `No flows yet.` |
| Site data | `Nothing saved — an agent calls save_site_data after signing in.` |
| Secrets | `No secrets yet.` |
| A workspace's Secrets | `No secrets for this workspace yet.` |
| Console, Network | `No messages since the last navigation`, `No requests since the last navigation` |

**UI-43.** A destructive action opens one confirm box, never two. The box names what goes and,
where it matters, what stays. Its confirm button is the verb and the count (`Clear 3 files`,
`Delete 2 screenshots`, `Forget`, `Clear`, `Delete`), is danger-coloured, and is disabled while the
action runs. Cancel, Escape and a click on the backdrop all cancel. A failed confirm leaves the box
open and shows the error in an alert, so an edit is not lost. Only one box is open at a time.

**UI-44.** A confirm opens for each of these, with a body that says:

- Clear downloads: lists each download with `— gone`, or `— copy in Files stays` when Files holds
  one of that name, or says there is nothing to clear.
- Clear screenshots, Clear recordings: the count, and that anything kept in Files stays.
- Delete a file (Files): that it goes for good and has no undo.
- Forget site data, Clear site data, Clear history: which entries go and which stay, as `goes` and
  `stays` rows.
- Delete a flow: that it is removed from the folder it lives in, and that a global flow goes for
  every workspace.
- Move a flow: which library it moves to and that other workspaces stop or start seeing it.
- Move a temp secret: that it moves into the global scope, where every workspace's agent can use it,
  and keeps its sites and its time left, then `<workspace> / <name>`.
- Delete a temp secret: that it is removed from the store for good and has no undo, then
  `global / <name>` or `<workspace> / <name>`.

End browser uses the browser's `confirm`, not the box.

**UI-45.** A button that acts is disabled when it cannot: End browser with no browser attached;
Clear downloads unless the browser is running, this workspace's files have loaded and no load is in
flight; Clear screenshots and Clear recordings when there are none or a load is in flight; Paste
unless Control is held.

**UI-46.** A section is an accordion: a button with `aria-expanded` and `aria-controls`, a caret, a count
pill and its actions. All start open except Capabilities and every Site data and History row past
the first. A fold is remembered by id for the life of the page, so a section that remounts keeps
its state.

**UI-47.** The page writes data as text. It renders no HTML from data: `{@html}` is forbidden by
lint, and captured console text, requests, cookies and flow arguments are shown as text nodes. A URL
is a link only when it starts `http://` or `https://`.

**UI-48.** A value is shown as a word or a mark where one will do. The Settings tab shows `●●●●` for
a sensitive value that is set and `—` for one that is not. A connected stream is a dot with no words,
and Secrets and Settings show no value a person could paste.

**UI-49.** Motion is polish only. A transition lasts at most 150 ms, runs only on a change within the
page (not on first paint or a route change), and is zero under `prefers-reduced-motion`.

## Secrets and Settings

**UI-51.** The Secrets tab shows `GET /admin/secrets` under a heading and one sentence, one card per
secret: its name, a scope pill, for a temp secret a `temp` pill and its countdown, warning pills
(`unusable until fixed`, `key unresolved`, `inline value`), its description, the reason it is
refused, its key pills with their source when not a file or temp and `unmasked` for a key set
`masked: false`, its `allowed` leash (`—` when none) and `from`, where its definition came from. The
tab's filter, actions and countdown are UI-85, its dialog UI-86 and its warning UI-87. The catalogue
is in [secrets-and-scope.md](secrets-and-scope.md).

The listing carries what a temp secret's card and the plaintext warning are drawn from: each temp
entry's `temp`, `ttl`, `expires_at` and `encrypted` (SEC-13), and the answer's `temp` flag,
`{engine, encrypted, warn_plaintext}` (SEC-78, SEC-83), which `GET /admin/workspaces/{key}/secrets`
carries too, beside that workspace's `enabled`. The routes that add, delete and move a temp secret
are SEC-80's.

**UI-52.** The Settings tab shows `GET /admin/settings`: a card per section, a row per setting with
its name, value and a source pill (`default`, `config`, `env` or `args`, weakest first, which is the
order of precedence), and an `i` that shows the setting's description. It is read-only and links to
the wiki's Configuration page. What it lists is in [config.md](config.md).

## The flows editor

**UI-53.** The Flows tab is a list and a panel side by side. A list row shows the flow's name, its
step count and a globe when the flow is shared. Picking a row, even the open one, loads the flow
document and puts its name in the hash without adding a history entry.

**UI-54.** The panel shows the name, a `🌐 global` pill when shared, the description, and three
buttons: edit, move and delete. Move is hidden in the `global` workspace. Below sit Params, then
Steps, and a detail pane that reads `Pick a parameter or a step to see what it holds.` Params say
`This flow takes nothing.` when none.

**UI-55.** A parameter row shows a type glyph and a required marker. A step row shows its action's
glyph (`❓` for a name the runner does not run), its id chip and a lock when the step types a secret.
Clicking a row shows its detail, and clicking the shown one hides it. A step's detail shows its
number, tool, note, arguments (a selector as `css …` or `xpath …`, a secret as `name / key`) and
`onError` and `return` only when set. A parameter's detail shows its type, required or optional,
description, default and the steps that read it, each a link to the step.

**UI-56.** Edit reads the flow again before it opens, so the editor holds the raw file with its
comments and not the copy on screen. A failed read alerts `Could not read that flow: <error>`. Save
sends the text as `PUT {yaml}`, and the box stays open with an alert on error.

**UI-57.** Move sends `POST …/move {to}` and delete sends `DELETE`. Afterwards the flow closes, the hash
returns to `…/flows` and the list reloads. A listing that does not hold the open flow closes it and
resets the hash; otherwise the listing reload also reloads the open flow. A deep link to a flow
opens it only once the listing says it exists.

**UI-58.** A flow file's shape is never trusted. A `steps` that is not a list, a `parameters` that is
not a mapping, a null step or a key such as `constructor` does not break the panel; the editor is the
way to fix it.

## The MCP App shell

**UI-60.** The MCP App is the `app` surface. It draws one view by the `component` name in a `show` result
(`context`, `console`, `network`, `request`, `file`, `files`, `folder`, `flows`, `flow`, `sites`,
`site`, `secrets`, `document`), from the data the result carries. The views are read-only: no
clear, keep or delete. The table from URI to component is in `mcp/show.py` ([surfaces.md](surfaces.md)).

**UI-66.** The shell drills down by calling `show` through `callServerTool`, never `sendMessage`.

**UI-67.** The shell shares the shown URI with `updateModelContext`, best effort. Nothing depends on
it.

**UI-68.** claude.ai ignores `size-changed` and reads the document's height, so the app sets
`documentElement.style.height` as well as letting `autoResize` report it.

**UI-69.** `read_resource` carries no app. It is the model's reading tool, and an app on it would be
drawn on every read.

## The design source

**UI-62.** The design is the Penpot project *Selenium Flow*. Its **Library** file holds the tokens and
every shared component, and each area has its own file linked to it: **Admin**, **Workspace**
(Session, Config, Site data, History), **Live**, **Files**, **Flows**, **Capture** (Console,
Network), **MCP App** (Show) and **Sessions** (was *Sub-sessions*, redrawn for UI-79 to UI-83).
Each page is one view and its states.

**UI-63.** *(proposed)* Where the drawing and the code differ, the code is the truth, and the drawing is
redrawn in the round that notices. A change to a view edits the drawing, and a change to behaviour
edits this file.

## Sub-sessions

> [Sessions as a list](#sessions-as-a-list) overtakes UI-64 and UI-65, and the browser mark, the
> `Sub-sessions` line and the state pill of UI-25, the mark and `kept · config` of UI-26, the End
> button's place in UI-27 and UI-31's heading.

The reasoning is in
[the multiplayer design](../plans/2026-11-13-multiplayer-sessions-design.md).

**UI-78.** The MCP App's view shows the caller's session as `workspace://current`
resolves it (WS-82), and names it, as a pill, when it is a sub-session.

## Sessions as a list

The reasoning is in [the sessions-list design](../plans/2026-11-27-sessions-list-design.md), and the
drawing is the Penpot file *Sessions* (UI-62). Main is shown, never treated differently.

**UI-79.** The workspace's masthead holds its name, a divider, its session chips, and at the end the
first note that holds, as text and never a pill: `never expires` when the workspace has a config,
`dormant` while it is dormant, `kept until <time>` when only temp secrets keep it, else nothing. Nothing on the page shows a browser mark:
the browser is a session's, and each chip names its own. The session tabs (Session, Live, Console,
Network, Site data) follow directly below, then a divider and the workspace tabs (Files, Flows,
Secrets, History, Config). A session's state (recording, capture, its last page) is on its Session tab,
never in the masthead.

**UI-80.** The chips appear whenever the workspace's list holds a session, even only one, in list
order (WS-81). Each shows the session's name, a dot filled while its browser is live, and its
browser and `last_used` as an age (`firefox · 4 m`, `idle · 40 m`). Every chip looks the same; only
the picked one stands out. There is no `Sub-sessions` label and no accent edge on the session area.
Past five, the rest are in a `+N` menu, and the picked one is never hidden in it. The chips are a
radio group with arrow keys. The address's `?session=` names the pick; with none, or a name no
longer listed, the page shows the head. Every request it makes names the picked session, and the
session tabs show that session's own row. The workspace tabs never follow the chips: History has a
session filter of its own, all sessions by default (WS-54), and Files lists every session's
downloads through that session's own route, under its name once there are two (WS-52). With an
empty list the session tabs show `No sessions yet.`, the page asks for nothing about a session, and
the workspace tabs work as ever.

**UI-81.** The Session tab's heading is `session · <name>` for the picked session,
with a `main` pill when it heads the list. That pill is the only place the page says main. A
session moved to the head (WS-86) shows only as the new order; the page adds no banner.

**UI-82.** `End <name>` ends the picked session's browser and sits in the toolbar,
opposite `← Workspaces`. `End all` joins it once the list holds two sessions. An empty list hides
both.

**UI-83.** A workspace's card in the list shows no browser mark, lists its sessions in
list order (name, live dot, browser and age), counts live browsers in its state pill (`2 open`,
`idle`), and reads `no sessions` when its list is empty. A dormant workspace's card is marked dormant
and drawn at half strength, with a `dormant` pill in place of the state pill, and shows no capture
pill and no sessions.

## Flow tags and the workspace's config

See [the flow tags design](../plans/2026-11-14-flow-tags-design.md) and
[the workspace config design](../plans/2026-11-14-workspace-config-design.md). Drawn in the Penpot
files **Flows**, **Workspace** (its Config page) and **Admin**.

**UI-70.** The Flows tab filters its list by tag. Picking tags builds a row that a flow
must match in full, and `or` adds another row, read as FLOW-55 reads a filter. The list says how many
of its flows pass, as `2 of 5`.

**UI-71.** A workspace has a Config tab after History. It shows WS-66's rows and edits
the file in a YAML editor. A save that is refused keeps the editor open with the reason under it.
Remove config deletes the file after a confirm (WS-65).
A saved change takes effect without a restart (WS-69).

**UI-72.** Each row of the Config tab shows its value and a source pill, `default` or
`workspace`, as the Settings tab's rows do. A `flows.global` row shows its filter as rows of tag
chips. Unset reads `every global flow`, and an empty list `no global flow`. A `secrets.entries` row
reads `no workspace secrets` when unset. Otherwise it shows one block per secret: its name and
description, a pill per key, `<key> · file <path>` or `<key> · env <name>` and ` · unmasked` for a key
set `masked: false`, and `allowed` with its origins, or `—`. It never shows a value. The section's
sentence is `The secrets this workspace maps from files or env vars on the server.`

**UI-73.** A workspace whose config is refused (WS-68) shows the reason in a banner on
every tab, with a way into the editor.

**UI-74.** A workspace's card in the list ends its meta line with what keeps the workspace, joined by
` · ` to the facts before it: `kept by ` and each keeper in order, `config`, `N flows`, `N kept
files`, `N temp secrets` (singular for one, the bare words `flows`, `kept files` and `temp secrets`
for a keeper whose count is 0, and the kind's own name for one the page does not know). When every
keeper has an expiry, the line ends with `expires in <time left>` of the latest. A workspace with no
keeper says nothing. The `kept` pill is not drawn. The Config tab's top line says `This workspace has
a config, so it never expires: dormant when unused, never gone.` with a config, and otherwise that the
workspace expires `workspace.ttl` after its last use (WS-63).

**UI-75.** A URL opens a workspace's Config tab directly, and it is the `config_url` of
WS-66.

**UI-76.** A flow's detail shows its tags as chips, and the flow list shows them under
each flow. Adding a tag offers the tags in use in the workspace and in `global`, with their counts,
as the admin types. Adding or removing a tag saves at once through
`PUT /admin/workspaces/{key}/flows/{name}/tags {tags}`, which validates the tags as FLOW-52 does
and rewrites only the document's top-level `tags` in its text, every other line kept as it was,
line endings included. A flow written as a flow-style mapping is refused, saying so.

**UI-77.** A `global` flow the workspace's filter does not offer (WS-67) is listed dimmed
with a `not offered here` pill. The admin can still open and edit it.

## Workspace state and temp secrets

Drawn in the Penpot file *Admin* (UI-62).

**UI-84.** Opening a dormant workspace makes it active, and nothing more. The page sends `POST
/admin/workspaces/{key}/open` only when the workspace's row says `state: 'dormant'`, once while the
page is open, and never before the row has arrived, so a deep link waits for it like any other tab.
It never sends it for an active workspace. Its answer is applied as the
workspace's row. A failure shows the server's sentence under the masthead and the page renders as
ever. Picking a dormant card in the list only navigates.

**UI-85.** The Secrets tab's heading row holds `Secrets`, **Add temp secret** and the warning (UI-87),
and under it `What flows can type without anyone seeing it: names, keys and where each may be used,
never a value.` Its scope chips are drawn only while an entry is drawn: `all`, the default, `global` only when a
global entry is drawn, and each workspace that has an entry drawn, sorted, one pressed at a time; a pressed workspace no longer drawn is forgotten and the
list reads `all`. A card's scope pill is `global` in grey or the entry's workspace in green. A temp
entry has a `temp` pill and `expires in <time left>`, redrawn every 30 seconds. A temp entry whose
`expires_at` has passed by the browser's clock is not drawn, and neither the chips nor the empty
state count it. One timer is set for the soonest expiry still ahead, never for longer than `2 ** 31 -
1` ms, and is set again after every fire; only a fire that finds an expiry passed reloads the
listing, so an entry the server still lists after its expiry stays hidden. The
actions: a global temp secret has **Delete**; a workspace's temp secret has **Move to global** and
**Delete**; a mounted, configured or mapped secret has none. Each asks first (UI-44), then reloads,
and a refusal alerts the server's sentence and leaves the box open (UI-43). The MCP App draws the
same card with no actions (UI-60).

**UI-86.** **Add temp secret** opens the page's one modal, `Add temp secret`, confirm `Add`. Its fields
are `Name`; `Description`, optional; key rows, each a key name and a value in a password field that
does not autofill, with **+ key** to add a row and a remove button on each row while there is more than
one; `Allowed sites`, an empty textarea with the hint `Required. One origin per line: scheme, host
and port, no path.` and the placeholder `https://app.example.com`; and `Expires after unused for`:
`1 hour`, `24 hours` (selected), `7 days`, `30 days` or `90 days`. The scope line reads `Global:
every workspace can use it.`, which sends `POST /admin/secrets`, or `Only <workspace> can use it.`,
which sends `POST /admin/workspaces/{key}/secrets` (SEC-80). The body is `{name, description, keys,
allowed_urls, ttl}`, with the name, description and key names trimmed, each value as typed, and each
non-blank line of the sites trimmed. Before anything is sent the dialog says `Fill in a name, at
least one key with its value, and at least one allowed site.` when one is missing, and ``Two keys are
named `<key>`.`` when two rows share a name; the server checks everything else. A 400 or a 409 keeps
the dialog open with what was typed and the server's sentence under the fields; any other failure
alerts and keeps it open (UI-43). The values are cleared when the add succeeds, on Cancel, Escape, a
click on the backdrop, when another box replaces the dialog and when the page goes, and never reach
the address, the history, a log, an alert or any field outside the dialog. A successful add reloads
the listing.

**UI-87.** When a Secrets listing's `temp.warn_plaintext` is true, the heading row shows `Temp secret
values are stored unencrypted on this server.` in the warning colour. It shows nothing when the flag
is false or absent, reads no other field of `temp`, opens no modal and leaves **Add temp secret**
enabled. Each view reads the `temp` of its own listing.

**UI-88.** A workspace has a Secrets tab between Flows and History, counting the listing's `count`,
at `#/workspaces/<key>/secrets`. It lists `GET /admin/workspaces/{key}/secrets` in the server's order,
the workspace's own then the global ones, with no scope filter, under **Add temp secret**, the
warning (UI-87) and `What this workspace's agent can type: its own secrets, then the global ones.
Never a value.` An empty listing reads `No secrets for this workspace yet.` with the button still
offered. The cards are UI-85's and the dialog is UI-86's, scoped to the workspace. Its own temp
secret has **Move to global** and **Delete**; a global one has no action; its own mapping has **Edit in
Config** (UI-89). The listing loads when the workspace opens, after the tab's own add, move or delete,
at a countdown's zero and as UI-37 says, and a failed load is tried again on the next push.

**UI-89.** **Edit in Config** on a mapping's card switches to the Config tab and scrolls the
`secrets.entries` row (UI-72) into view. It does not open the editor. The hash changes, so Back returns
to the Secrets tab.
