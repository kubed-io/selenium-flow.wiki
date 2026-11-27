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
| `#/workspaces/<key>/<tab>` | a workspace tab: `session`, `files`, `flows`, `site-data`, `history`, `console`, `network` or `live` |
| `#/workspaces/<key>/flows/<name>` | Flows with that flow open |
| `#/workspaces/<key>/site-data/<host>` | Site data with that host open |
| `#/workspaces/<key>/network/<id>` | Network with that request open |
| any workspace hash, then `?session=<name>` | the picked sub-session (UI-65); absent reads as the default |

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

- the browser's mark (a glyph for Chrome, Firefox, Edge and Safari, a globe otherwise);
- the name pill: the workspace's name, else its owner, else `workspace`;
- the Grid session id, or `no browser`;
- a state pill: `open`, `idle` or `unknown` (a browser the Grid's listing could not confirm);
- a capture pill when capture was asked for: `● capture` while entries are arriving, `capture
  paused` otherwise;
- a meta line: browser and version, counts per file kind (zero counts left out), the age of the
  start, the node, and `by <opener>` (`token` or the OIDC username);
- the last page's URL;
- when the workspace has sub-sessions, a `Sub-sessions` line of each by its label, a filled dot while
  its browser is live, and its browser (`idle` with none).

**UI-26.** A workspace opens on a card and a row of tabs. The card is the workspace only (UI-64): the
mark, the name and, for a kept workspace, `kept · config`. It is blank until the workspace's row
arrives.

**UI-27.** The detail view has a Back button to the list and an End browser button, disabled unless the
picked session's browser is attached. It asks through the browser's `confirm`, then sends
`DELETE /admin/workspaces/{key}/session`, with `?session=<name>` for a sub-session (WS-17). The
workspace and its context stay. A failure alerts `Could not end the browser: <error>`. A success closes
the overlays about the browser's downloads and reloads Files and Flows. With sub-sessions the button
is in the chips row, reads `End <label>`, and is joined by `End all`: a confirmation lists each
session (`<label> · <browser>`, or `<label> · idle, no browser`) and sends
`POST /admin/workspaces/{key}/end-all`, which ends every session's browser and keeps every record.
Clear downloads is per session: each session's group has its own Clear, enabled only while that
session's browser is live, whose confirmation names the session and lists that session's files.

## A workspace's tabs

**UI-28.** The tabs, in order (UI-64), each routed by UI-18, with a divider after Site data:

| Tab | What it is for | Count | Routes and rules |
|---|---|---|---|
| Session | What the workspace asks for, what the Grid gave, and every capability the last open sent | none | the pushed row |
| Live | The browser's screen | none | [live-view-and-control.md](live-view-and-control.md) |
| Console | The page's console | entries | [capture.md](capture.md) |
| Network | The page's requests | requests | [capture.md](capture.md) |
| Site data | What is saved per host | hosts | [site-data.md](site-data.md) |
| Files | Downloads, Screenshots, Recordings and Files | files in the row | [workspace-files.md](workspace-files.md) |
| Flows | The saved flows and the open one | flows, or `off` | [saved-flows.md](saved-flows.md) |
| History | Where the workspace has been | hosts | [site-data.md](site-data.md) |
| Config | The workspace's config | none | UI-71 |

**UI-30.** Console and Network are disabled (`aria-disabled`, muted, with a title) when the row says
capture is off, and their pane then says `Capture is off for this workspace. Open the browser with
open_session(capture=true).` Live is disabled with a title that gives the first reason that holds,
in this order: `no live view · switched off`, `no live view · grid not answering`, `no live view ·
no browser`, `no live view · headless`, `no live view · this Grid has no VNC`.

**UI-31.** The Session tab shows a workspace group (headed `session · <label>` once the workspace has a
sub-session, and then of the picked session) and, once a browser has been opened, a Grid
group, then a Capabilities section that starts closed. A fact with no value is left out.

- The workspace group: the key and who holds it (only for an unnamed workspace), the browser asked
  for with its version (`latest` when none), the window, insecure, headless, record and capture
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

**UI-32.** Which panes stay mounted: Session, Files, Flows, Site data and History stay mounted and
are hidden when another tab is up, so a folded section stays folded. Live, Console and Network are
mounted only while shown, so leaving the tab closes a live socket or stream.

## How the page stays current

**UI-33.** The workspace list is pushed. `GET /admin/workspaces` answers the rows, `live_enabled` and
`events_url`, a signed path for the stream because `EventSource` cannot send a header (AUTH-29).
The page opens `events_url` once, resolved against the page's base, and applies every message as
the new list. The indicator is a dot while the stream is live, `connecting…` before it opens and
`reconnecting…` after an error.

The rows are workspaces only, never a sub-session's record. Each carries `sessions`, the default
first and then each sub-session that still has a record, as `{name, label, default, live,
browser}`; a workspace made only by opening a sub-session in it lists with no browser. The row's
own session fields are the default's. `GET /admin/workspaces/{key}/session` answers one session's:
`{key, session, label, default}` and those fields, with `url` the session's page.

A route about one session takes `?session=`, the default when absent: that one, end browser
(`DELETE .../session`), console, network and its request body, the tail, and site data. A name with
no session is a 404 and a name that cannot be a session's a 400. The site data listing orders its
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

- Files reloads when `files_rev`, which also holds the browser id, changes.
- Flows reloads when `flows_rev` changes, which covers the workspace's flows and the shared ones.
- Site data and History both reload when either revision changes, or any session's own
  `site_data_rev` does, since each reads the other and History counts every session's snapshot.

**UI-38.** When a push shows a different browser id, or `live` flipped, the page closes the
lightbox and any confirm that acts on the browser's downloads, blanks the Downloads grid, and forces
a reload of Files. A different browser is a different download store.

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
| Secrets | `No secrets are configured on this server.` |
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
secret: its name, warning pills (`unusable until fixed`, `key unresolved`, `inline value`), its
description, the reason it is refused, its key pills with their source when not a file and
`unmasked` for a key set `masked: false`, its
`allowed` leash (`—` when none) and `from`, where its definition came from. The catalogue is in
[secrets-and-scope.md](secrets-and-scope.md).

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

> *(proposed)* [Sessions as a list](#sessions-as-a-list-proposed) overtakes UI-64 and UI-65 once it
> is built, and the browser mark, the `Sub-sessions` line and the state pill of UI-25, the mark and
> `kept · config` of UI-26, the End button's place in UI-27 and UI-31's heading.

The reasoning is in
[the multiplayer design](../plans/2026-11-13-multiplayer-sessions-design.md).

**UI-64.** The workspace page is split by scope. The workspace card shows the workspace
only: its name, whether it is kept, and its config. Below it, the session tabs (Session, Live,
Console, Network, Site data), a divider, then the workspace tabs (Files, Flows, History, Config).
With only the default session, that is all: today's page with the tabs in this order. The
session's state (recording, capture, its last page) is on its Session tab, never on the card.

**UI-65.** When a workspace has a sub-session, chips appear directly above the session
tabs: `default` first, a divider, then each sub-session by its label, with a filled dot while its
browser is live. Past five, the rest are in a `+N` menu. The session tabs show the picked session,
and a sub-session is marked by its chip and an accent edge on the session area, never by a line of
helper text. Each chip carries its browser, and its dot says whether that browser is live. The
workspace tabs never follow the chips; History has a session filter of its own,
all sessions by default (WS-54). Files lists each session's downloads under its label, since a
download is its browser's (WS-52), and its routes take `session`, the default when absent. The
button that ends a browser names the picked session ("End
tester"), and End all ends every session's browser.

**UI-78.** The MCP App's view shows the caller's session as `workspace://current`
resolves it (WS-72), and names it, as a pill, when it is a sub-session.

## Sessions as a list *(proposed)*

The reasoning is in [the sessions-list design](../plans/2026-11-27-sessions-list-design.md), and the
drawing is the Penpot file *Sessions* (UI-62). Main is shown, never treated differently.

**UI-79.** *(proposed)* The workspace's masthead holds its name, a divider, its session chips, and
`never expires` at the end when the workspace is kept. Nothing on the page shows a browser mark:
the browser is a session's, and each chip names its own. The session tabs follow directly below.

**UI-80.** *(proposed)* The chips appear whenever the workspace's list holds a session, even
only one, in list order (WS-81). Each shows the session's name, a dot filled while its browser is
live, and its browser and `last_used` as an age (`firefox · 4 m`, `idle · 40 m`). Every chip looks
the same; only the picked one stands out. There is no `Sub-sessions` label and no accent edge on
the session area. Past five, the rest are in a `+N` menu. With an empty list the session tabs show
`No sessions yet.`, and the workspace tabs work as ever.

**UI-81.** *(proposed)* The Session tab's heading is `session · <name>` for the picked session,
with a `main` pill when it heads the list. That pill is the only place the page says main. A
session moved to the head (WS-86) shows only as the new order; the page adds no banner.

**UI-82.** *(proposed)* `End <name>` ends the picked session's browser and sits in the toolbar,
opposite `← Workspaces`. `End all` joins it once the list holds two sessions. An empty list hides
both.

**UI-83.** *(proposed)* A workspace's card in the list shows no browser mark, lists its sessions in
list order (name, live dot, browser and age), counts live browsers in its state pill (`2 open`,
`idle`), and reads `no sessions` when its list is empty.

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
chips. Unset reads `every global flow`, and an empty list `no global flow`.

**UI-73.** A workspace whose config is refused (WS-68) shows the reason in a banner on
every tab, with a way into the editor.

**UI-74.** The workspaces list shows a `kept` pill on a workspace with a config, and
the Config tab says whether the workspace is kept or expires `workspace.ttl` after its last use
(WS-63).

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
