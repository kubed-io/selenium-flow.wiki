# Resource URIs: `session://` for what dies with the browser

> **History.** Shipped, and held by [workspaces-and-sessions.md](../specs/workspaces-and-sessions.md):
> the two schemes and the no-session answer (rulings 1 to 3, 5 to 8; WS-44) and the moved URIs
> (rulings 4 and 11, WS-45). Rulings 9, 10 and 13 (the HTTP listing, Files without downloads, the
> app's chip) are in [workspace-files.md](../specs/workspace-files.md),
> [surfaces.md](../specs/surfaces.md) and [admin-ui.md](../specs/admin-ui.md). Ruling 12, the
> resource prefix for a merged gateway, was never built.

**Status: SETTLED 2026-10-29, issue #99, pull request #100.
Rulings 1-5 and 12 are Dr K's, from the issue thread of 10-29. Rulings 6-11
and 13 are the agent's calls, confirmed by Dr K when he approved the plan on
10-29; each still says what it would cost if it were wrong. Two details were
settled while #100 was built: ruling 9's listing publishes a 400 of its own,
and ruling 11's prefix also matches before a `?`.** This spec builds on
`2026-10-09-workspaces-rename-design.md`. Its ruling 1 (no aliases) and ruling 8
("session" is the live browser, and "no session is open in this workspace") are
the rules this one follows. The plan is
`docs/superpowers/plans/2026-10-29-session-uris.md`.

## Brief

The 10-09 rename made *workspace* the box a caller names and *session* the live
browser open in it. Every resource is still `workspace://…`, whatever it lasts
as long as. Issue #99 asked whether the URI could say which of the two you are
reading.

Dr K, 2026-10-29: *"Looking back is the main job. Capture outlives the browser
on purpose."* The resources follow how long their data actually lasts, not
which subsystem produces it. Only what dies with the browser moves.

## Research that shaped it

Checked against the code on 2026-10-29, and again on #100.

- **The capture buffer belongs to the workspace, not the browser.**
  - `capture/store.py`: `Capture._cache` is a `TTLCache` keyed by workspace
    name. Its TTL is `capture.ttl` (default 10 800 s), sliding on each entry.
  - A new session's `attached()` reuses the workspace's buffer, clearing only
    `in_flight`, so `?pages=` can reach back into an earlier browser.
  - Only an explicit open without capture discards it
    (`workspaces.py:1140-1143`, programme R9).
  - `Workspaces.captured()` answers with no browser open.

  The Grid reaps an idle browser after about 300 s, so most console reads
  happen after the browser has gone. This is the capture design's first job,
  "why didn't my action work".
- **Downloads really are the browser's.** They are the Grid's managed downloads
  (`actions.grid.files(session_id)`). A link to one is signed over the browser
  id (`links.file_url`, path `/files/{session_id}/{name}`), and they disappear
  when the browser ends. With no browser open:
  - the folder listing answers empty (`http/files.py` `listing_of`, through
    `folder`);
  - an item read and `upload_file(file=…)` refuse with "a download is read from
    a browser, and none is open" (`read_file`, ~617), and `keep_file` with the
    same words plus ": open_session first" (`keep`, ~561).

  Their URI today is `workspace://files/downloads[/{name}]`.
- **`listing_of` is shared with the admin.** `sections` (the admin's Files
  pane, through `http/admin/files.py`) calls it for downloads with an explicit,
  possibly empty, `session_id` and expects `[]`. So a no-session refusal
  belongs in `folder`, the resource's own reader, and never in `listing_of`.
- **`root` asks the Grid only to count downloads** (`downloads_count`). With
  the downloads folder gone from it, `workspace://files` never calls the Grid.
- **Precedent for the no-session sentence.** `network_body` already refuses a
  body once the session has ended. Its message is `BODY_CLOSED`
  (`core/actions.py:80`): "no session is open in this workspace; a body lives
  only as long as its browser". `faults.NoSession` is a `ValueError` and not in
  `errors.GONE`, so over HTTP it is a 400 and over MCP a tool error.
- **`workspace://current`** (`Workspaces.describe`, `GET /browser`) mixes the
  two lifetimes.
  - The workspace's: `workspace`, `named_by`, `principal`, `settings`, `url`
    (the history's top entry), `site_data`, `store`, `capture`, `captured`.
  - The browser's: `live`, `recording`, `capturing`, `in_frame`.
  - Both: `window`, `grid_timeout` and `version` describe the last session but
    are kept after it ends, "because it is what the next one will get".
    `browser` is a setting.
- **The schemes this server serves:**
  - `workspace://`, `flow://` and `secret://` are ours to name.
  - `skill://` is not. FastMCP's `list_skills` and the Skills extension find a
    skill by that scheme (AGENTS.md, "The URI shape is not ours to choose").
  - `ui://` is not. MCP Apps requires it.
- **The refusal** is `names.retired_uri` (`names.py:222-233`). It rewrites any
  `session://x` to `workspace://x`, and is called from `mcp/show.py:118`
  (`row_for`), `mcp/mirror.py:173` (`read_resource`) and `http/files.py:183`
  (`parse_uri`, which `keep_file`, `upload_file` and the item read go
  through). A direct MCP `resources/read` of a retired URI is not refused, just
  not found. That is true today too.
- **Where else a downloads URI or the scheme list is written** (found on #100,
  not in the first draft):
  - `show`'s own description lists the schemes it draws: "a workspace://,
    flow://, secret:// or skill:// URI" (`mcp/show.py` `DESCRIPTION`).
  - `read_resource`'s answer for a binary file points at `workspace://files`
    for the link, and only for a URI under `workspace://files/`
    (`mcp/mirror.py` `_binary`).
  - The app's Files view drills into a folder through the root listing's
    `folders` (`FilesView.svelte`). The root's downloads entry is the only way
    the app reaches downloads today.
  - `test_wiki.py` counts each tree's operations by path prefix (`/files`
    against `FILE_ENDPOINTS`), and `test_kept_files.py` builds every route as
    `/files{template}`. Both assume `FILE_ROUTES` is under `/files`.
  - `WorkspaceDetail.svelte`'s hit is the admin's
    `DELETE /admin/workspaces/{key}/files/downloads`, which ruling 9 leaves
    alone.
- **MCP on schemes** (spec 2025-11-25, Resources): a custom URI scheme MUST
  follow RFC 3986, whose scheme grammar allows `-`, `+` and `.`. A client reads
  a resource through the server that listed it, so two servers serving one
  scheme do not collide in the protocol.
- **agentgateway** (Dr K, 10-29):
  - selenium-flow's backend has one target, selenium-flow alone, so no URI
    is rewritten today;
  - a backend with several targets namespaces every resource URI with its
    target's name, `<target>+<uri>`, and mcp-kb's `kb+skill://` is that. So
    `workspace://` cannot collide with another server's, even merged;
  - the gateway rewrites URIs in the protocol only (lists, reads), never in
    text or in tool arguments. mcp-kb handles that with its `Kb-Resource-Prefix`
    setting (kubed-io/mcp-kb `catalogue/addressing.py`, its wiki's
    `Agentgateway` page).
- **Footprint of `files/downloads`:** 34 files, saga excluded.
  - Code: `http/files.py`, `mcp/completions.py`, `mcp/show.py`,
    `mcp/mirror.py`, `spec/schemas.py`, `spec/builder.py` (`_mcp_tools`,
    `_file_paths`).
  - The UI: `FilesView.test.ts` and `App.test.ts` fixtures; `ContextView`
    (ruling 13).
  - Docs: the skill's SKILL.md and `references/WORKSPACES.md`, README,
    AGENTS.md, and the wiki's `Files.md`, `Workspaces.md`, `Deployment.md`,
    `Actions.md`, `_Sidebar.md`, and the generated `list_downloads.md` and
    `list_files.md`. `Administration.md`'s hit is the admin path and stays.
  - Tests: about ten files, and `tests/golden/openapi.json`.

## Rulings

1. **Console and network stay `workspace://`** (Dr K, 10-29), and their
   lifetime does not change: `workspace://console`, `workspace://network` and
   `workspace://network/{id}`, with their query templates. Capture outlives the
   browser on purpose (capture design, programme R9).
2. **Downloads move to `session://`** (Dr K, 10-29). They die with the browser.
3. **With no browser open, a `session://` read says "no session is open in this
   workspace"** (Dr K, 10-29), in the rename spec's words (its ruling 8). It is
   not an empty answer.
4. **No aliases** (Dr K, 10-29; the rename spec's ruling 1). A URI that moved is
   refused with its new spelling, wherever a URI is taken.
5. **The two schemes stay plain words, `workspace://` and `session://`** (Dr K,
   10-29). There is no `selenium-flow://` scheme and no
   `<scheme>://<server>/<name>` pattern. A merged gateway backend already
   namespaces every URI with its target's name, so these cannot collide. See
   *The scheme*.
6. **`workspace://current` stays whole and keeps its URI and shape** (agent's
   call, confirmed by Dr K, 10-29). See *`current`*. Cost if wrong: a later split is additive, a new
   `session://current` beside it.
7. **The new URIs are `session://downloads` and `session://downloads/{name}`**
   (agent's call, confirmed by Dr K, 10-29). No `files/` segment: Files is the
   workspace's, and the session has nothing else that would need a folder.
   Cost if wrong: a rename of two templates.
8. **The no-session answer for downloads** (agent's call, confirmed by Dr K,
   10-29) is a `faults.NoSession` reading "no session is open in this
   workspace; a download lives only as long as the browser that took it". It is shaped like `BODY_CLOSED` and does not
   say "call open_session", because a new browser does not have the old one's
   downloads. The listing (`session://downloads`, `GET /browser/downloads`)
   raises it too, instead of answering empty (ruling 3). The same sentence
   replaces both of today's wordings in `keep_file`, `upload_file` and the item
   read. The admin's Files pane keeps its empty Downloads section. Cost if
   wrong: a wording change.
9. **The HTTP listing follows the URI: `GET /browser/downloads`** (agent's
   call, confirmed by Dr K, 10-29) replaces `GET /files/downloads`, tagged
   `browser`. `/browser` is already the session's tree (`POST /browser` opens
   it, `GET /browser` is `workspace://current`). `PUT /files/{folder}/{name}/kept`
   stays as it is, with `downloads` still a valid `{folder}`: keeping lands
   *in* Files, and the path names where the file is kept from. The admin API
   (`/admin/workspaces/{key}/files/downloads`, the Files pane) and the signed
   link path (`/files/{session_id}/{name}`) are unchanged; neither is a URI.
   Its published 400 is its own, built on #100 (`spec/builder.py` `_FILE_400`):
   "No session is open in this workspace: a download lives only as long as the
   browser that took it. Or an unusable workspace name." The shared one is about
   `DATA_DIR`, which does not apply here. `GET /files/downloads` is gone and
   answers 404 like any unknown path (see *Open*).
   Cost if wrong: one path, plus its OpenAPI entry.
10. **Files stops listing downloads** (agent's call, confirmed by Dr K, 10-29).
    - `workspace://files` drops the downloads folder and its count, and its
      description names `session://downloads` once, as where the open
      browser's downloads are. It then never calls the Grid.
    - `downloads` stays a reserved name in Files (`RESERVED_IN_FILES`), so a
      `workspace://files/downloads/…` URI is always the moved one and can be
      refused (ruling 11) rather than read as a file.

    Cost if wrong: the reserved name could be freed later.
11. **The refusals** (agent's call, confirmed by Dr K, 10-29): `names.retired_uri`
    becomes a table (`names.MOVED`), tried in order, and the first prefix that
    matches wins. A prefix matches the URI itself, or the URI followed by `/`
    or by `?` (the `?` added on #100, so `workspace://files/downloads?x=1` is
    refused too):

    | Given | Answer |
    |---|---|
    | `workspace://files/downloads` or `…/downloads/{name}` | "`…` is now `session://downloads[/{name}]`" |
    | `session://files/downloads` or `…/downloads/{name}` (the spelling from before 10-09) | "`…` is now `session://downloads[/{name}]`", straight to where it is now |
    | `session://downloads` or `session://downloads/{name}` | served (no refusal) |
    | any other `session://x` (`files/…`, `current`, `site-data…`, `console…`, `network…`) | "`session://x` is now `workspace://x`", as today |

    The refusal stays where it is today: `show`, `read_resource`, and every
    tool that parses a file URI (`keep_file`, `upload_file`), so a saved flow
    names its own fix. Cost if wrong: none expected; this is the rename's rule
    narrowed.
12. **If selenium-flow is ever merged behind agentgateway, it follows mcp-kb's
    pattern** (Dr K, 10-29). The gateway would show a client `<target>+<uri>`
    in the protocol and leave text and tool arguments alone. So selenium-flow
    would need a resource-prefix setting, like mcp-kb's `Kb-Resource-Prefix`
    (kubed-io/mcp-kb `catalogue/addressing.py`), that:
    - **writes `<target>+` before every scheme it serves wherever it writes a
      URI in text:** the handshake instructions, the failed-call hint
      (`workspace/calls.py` `SEE_ERRORS` / `SEE_FAILED`), errors, and `show`'s
      inventory;
    - **strips it from URIs it receives in tool arguments:** `upload_file`,
      `keep_file`, `show` and `read_resource`.

    **Not built in this change.** It is recorded so the URI changes here do not
    make it harder. The agent adds, for whoever builds it:
    - Dr K named `workspace://`, `session://`, `skill://` and `ui://`. The
      server also serves `flow://` and `secret://`, which would need the
      prefix too.
    - Text also includes the `uri` and `keep_with` fields inside tool results
      and resource bodies (file listings, network rows, `network_body`). The
      gateway rewrites only the protocol's own URI fields, not those.
    - Stripping in the parsers (`names.retired_uri`'s callers,
      `http/files.parse_uri`) also covers a saved flow's steps, which reach
      those parsers without being tool arguments.
    - `mcp-kb`'s `addressing.py` is the reference for the exact list.
13. **The app reaches downloads from `workspace://current`** (agent's call,
    confirmed by Dr K, 10-29). Ruling 10 takes the downloads chip out of the Files view, which was the app's only
    way to them. `ContextView` gains a **Downloads** chip, shown while `live`,
    that calls `show("session://downloads")`. It carries no count, since
    `current` has none and counting would cost a Grid call on every read.
    Cost if wrong: a person in the app reaches downloads only by asking the
    model to show them.

## The scheme

Settled by Dr K, 10-29 (ruling 5): **`workspace://` and `session://`**.

One named scheme was weighed against them: `selenium-flow://workspace/…` and
`selenium-flow://session/…`. It would have kept generic words from colliding
with another server's. That turned out to be no reason:

- selenium-flow's gateway backend has one target, so nothing is merged today.
- A merged backend namespaces every URI with its target's name
  (`<target>+<uri>`), so the protocol never sees a collision either way.
- A named scheme could not have been the only one anyway. `skill://` (FastMCP's
  skill discovery) and `ui://` (MCP Apps) are not ours to rename.
- It would have moved every resource URI, about 115 files where this change
  touches 34, and nearly doubled each URI's length in the text a model reads.

What merging does break is text: the gateway rewrites URIs in the protocol, and
the URIs selenium-flow writes in sentences and fields would keep the unprefixed
spelling. That is ruling 12's resource prefix, and it is the same work whatever
the schemes are called.

## Design

### The URIs after the change

| URI | Lifetime | Change |
|---|---|---|
| `workspace://current` | the workspace (and the session open in it) | none (ruling 6) |
| `workspace://site-data`, `…/{site}` | the workspace | none |
| `workspace://files`, `…/{name}` | the workspace | the root listing drops downloads (ruling 10) |
| `workspace://files/screenshots[/{name}]`, `…/recordings[/{name}]` | the workspace | none |
| `workspace://console[{?level,pages}]` | the workspace, `capture.ttl` | none (ruling 1) |
| `workspace://network[{?filter,pages}]`, `…/{id}` | the workspace, `capture.ttl` | none (ruling 1) |
| `session://downloads` | the session | was `workspace://files/downloads` |
| `session://downloads/{name}` | the session | was `workspace://files/downloads/{name}` |
| `flow://…`, `secret://…`, `skill://…`, `ui://…` | | none |

### `current`

It stays whole, at `workspace://current` (ruling 6). The reasons:

- **An agent asks one question.** It wants to know what it has and whether a
  browser is open. `live: false` answers the second part without an error, and
  "call open_session" is the branch the agent already knows. A split would make
  `session://current` an error in exactly the state where the answer matters
  most.
- **The line is not clean.** `window`, `grid_timeout` and `version` describe a
  session but are kept after it ends, on purpose. They would belong to neither
  half.
- **One HTTP operation already maps to it.** `GET /browser` is
  `currentWorkspace`, and AGENTS.md names `workspace://current` as the
  sanctioned shape: "this caller's workspace and the session open in it".

Its description already says "the session (browser) open in it". Only the
sentence about capture changes: it says what was captured is the workspace's
and outlives the browser.

Considered and not taken: nesting the browser's fields under a `session`
key (`null` when none is open). It would show the vocabulary in the JSON, but
it changes a shape that the UI, the OpenAPI document and agents read, and the
kept fields above still would not fit.

### Downloads

- **`http/files.py`.** `FOLDER_URI[DOWNLOADS]` becomes `"session://downloads"`,
  so `ITEM_URI[DOWNLOADS]` is `"session://downloads/{name}"`, and `uri_of`,
  `describe` (and so `keep_with`) and every reader of `FOLDER_URI` follow with
  no code of their own.
  - `parse_uri` learns the `session://downloads/` prefix and still returns
    `(DOWNLOADS, name)`, so `keep`, `read_file` and `url_for` keep their
    branches. Under `workspace://files/` only `screenshots` and `recordings`
    are folders.
  - `SHAPES`, `DESCRIPTION`, `FOLDER_DESCRIPTION` and `ITEM_DESCRIPTION` name
    the new URIs.
  - `root` drops the downloads folder (ruling 10), and `downloads_count` goes
    with it. Without a `DATA_DIR`, `root` and the three Files folders answer
    `OFF` (keeping is not enabled), since nothing they list comes from the
    browser any more. `NOTHING` is left to `sections`, the admin's.
  - `folder(…, DOWNLOADS)` with no browser raises ruling 8's `NoSession`
    instead of answering `[]`, and its result loses `browser`, which would
    always be true. `listing_of` is unchanged, so the admin's pane is too.
- **`mcp/completions.py`:** `DOWNLOAD_NAMES` and its template key move.
  Completions already swallow a failed read, so with no browser they suggest
  nothing.
- **`mcp/show.py`:** the downloads folder and item rows move to the
  `session://` URIs. Their component names (`folder`, `file`) do not change.
  `DESCRIPTION` names `session://` among the schemes it draws.
  `test_show_inventory`'s exemption for the Grid's downloads stays, at the new
  URI: an idle test workspace now gets an error, not an empty list.
- **`mcp/mirror.py`:** a binary download read through `read_resource` points
  at `session://downloads` for its link, as a file under `workspace://files/`
  points at `workspace://files`.
- **The HTTP listing.** `FILE_ROUTES` holds each route's whole path under the
  mount (`/files`, `/files/screenshots`, `/files/recordings`,
  `/browser/downloads`, `/files/{folder}/{name}/kept`), so `_routes`, the spec
  builder and the tests read one table and none adds `/files` itself.
  `downloads` stays in `FILE_ENDPOINTS`: it is still the files surface's, one
  to one with its resource.
- **`spec/builder.py` and `spec/schemas.py`:** `_mcp_tools` already reads
  `FOLDER_URI[DOWNLOADS]`, so `x-mcp-resource` follows. `_file_paths` tags the
  downloads operation `browser` and the rest `files`. `listDownloads`' and
  `listFiles`' descriptions, `FileFolder` and `FolderList` lose downloads'
  `browser` and say the new URI; `FileFolder`'s name enum loses `downloads`.
  The golden file is regenerated.

### The refusal

`names.retired_uri` becomes a short ordered table of `(old prefix, new prefix)`
pairs, as ruling 11 lists them. Its comment cites this spec beside the rename's
ruling 5. `RETIRED_SCHEME` goes, since `session://` is no longer retired as a
whole.

### Words a model reads

The answer to the issue's item 4, confirmed with the plan: no sweep. "Session" already means the
live browser everywhere since the rename (its ruling 8). This change edits only
the sentences that:

- name a downloads URI or the Files folders: the tool docstrings in
  `mcp/tools.py` (`upload_file`), `core/actions.py:965`, `keep_file`'s
  description, `show`'s and `read_resource`'s, and the skill's SKILL.md and
  `references/WORKSPACES.md`;
- describe what was captured: `workspace://current`'s capture sentence, and
  the console and network listings, each say once that what was captured is
  the workspace's and stays readable after the browser has gone.

The handshake's reading pointer lists example URIs once (`mcp/tools.py:207`)
and gains `session://downloads`.

## Where it lands

- **Code:**
  - `names.py`, `http/files.py`, `mcp/completions.py`, `mcp/show.py`,
    `mcp/mirror.py`, `mcp/tools.py`, `mcp/resources.py` (the capture
    sentences);
  - `core/actions.py` (a docstring), `spec/builder.py`, `spec/schemas.py`.
  - `routes.py` does not change: the listing is the files surface's route,
    registered by `http/files.py` at its new path.
- **The UI:** `ContextView.svelte` (ruling 13), `lib/types.ts` (`browser` off
  `FolderRef` and `FolderData`), and the fixtures in `FilesView.test.ts`,
  `App.test.ts` and `ContextView.test.ts`.
- **Generated:** `tests/golden/openapi.json`, and the wiki's tool and resource
  pages via `python scripts/generate_wiki.py`. `list_downloads.md` keeps its
  name and says the new URI and path.
- **Wiki, hand-written:** `Files.md`, `Workspaces.md`, `Deployment.md`,
  `_Sidebar.md`. Earlier specs, plans and `docs/saga/` are not edited.
- **The skill:** `skills/selenium-flow/SKILL.md` and `references/WORKSPACES.md`.
- **README.md** (181, 197, 198) and **AGENTS.md**:
  - the `session://` paragraph under "Everything to read is a resource" narrows
    to ruling 11;
  - the vocabulary section gains one line: `session://` is what dies with the
    browser.
- **CHANGELOG** `[Unreleased]`, one line: `**BREAKING:** a browser's downloads
  are now \`session://downloads\` (and \`GET /browser/downloads\`);
  \`workspace://files/downloads\` is refused with the new spelling.`

## Tests (for the plan)

- `test_names.py`: each row of ruling 11's table, including that
  `session://downloads/x` is not refused, `session://files/downloads/x` goes
  straight to `session://downloads/x`, and `session://files/x` still points at
  `workspace://`.
- `test_file_sections.py`, `test_file_surfaces.py`, `test_kept_files.py`,
  `test_resources.py`:
  - a download's `uri` and `keep_with` use `session://downloads`;
  - the Files root has no downloads folder and makes no Grid call;
  - with no session, the listing, the item, `keep_file` and `upload_file` each
    give ruling 8's sentence (400 over HTTP);
  - the admin's sections still answer an empty Downloads with no browser.
- `test_show.py` / `test_show_inventory.py`: the moved rows. `show` on a
  `workspace://files/downloads` URI is refused with the new spelling.
- `test_openapi.py`: `/browser/downloads` carries
  `x-mcp-resource: session://downloads` and the `browser` tag, and
  `/files/downloads` is gone.
- `test_wiki.py` and the golden file pass against regenerated output.
- `ContextView.test.ts`: the chip while live, none while idle.
- No integration flow (AGENTS.md): nothing a person would see break escapes a
  unit test.

## Open

- **`GET /files/downloads`** now answers a plain 404, and this API's 404
  otherwise means "the browser is dead, call `/browser/open`", so a client
  retrying on 404 would open a browser for nothing. Rulings 4 and 9 and the
  BREAKING changelog line cover the move as built. A 400 naming
  `GET /browser/downloads` would be a refusal rather than an alias, but it adds
  a route, so it waits on Dr K.

## Out of scope

- Any change to capture's lifetime, or to `network_body` (it is a tool, and
  already says "no session is open in this workspace").
- Moving `flow://`, `secret://`, `skill://` or `ui://`.
- The resource-prefix setting for a merged gateway backend (ruling 12): recorded
  here, built only if selenium-flow is ever merged.
- The admin API's paths, the signed link paths and the Files pane's layout
  (ruling 9).
- Rewriting saved flows (the rename's ruling 5).
