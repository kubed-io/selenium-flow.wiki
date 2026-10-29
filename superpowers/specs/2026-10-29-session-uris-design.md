# Resource URIs: `session://` for what dies with the browser

**Status: DRAFT 2026-10-29, issue #99.
Rulings 1-5 and 12 are Dr K's, from the issue thread of 10-29. Rulings 6-11
are the agent's proposals. Dr K has not yet ruled on them; each one says what
it costs if it is wrong.** This spec builds on `2026-10-09-workspaces-rename-design.md`.
Its ruling 1 (no aliases) and ruling 8 ("session" is the live browser, and "no
session is open in this workspace") are the rules this one follows.

## Brief

The 10-09 rename made *workspace* the box a caller names and *session* the live
browser open in it. Every resource is still `workspace://…`, whatever it lasts
as long as. Issue #99 asked whether the URI could say which of the two you are
reading.

Dr K, 2026-10-29: *"Looking back is the main job. Capture outlives the browser
on purpose."* The resources follow how long their data actually lasts, not
which subsystem produces it. Only what dies with the browser moves.

## Research that shaped it

Checked against the code on 2026-10-29.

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
  id (`links.file_url`), and they disappear when the browser ends. With no
  browser open:
  - the listing answers empty (`http/files.py` `listing_of`);
  - an item read, `keep_file` and `upload_file(file=…)` refuse with "a download
    is read from a browser, and none is open" (`http/files.py` ~561, ~617).

  Their URI today is `workspace://files/downloads[/{name}]`.
- **Precedent for the no-session sentence.** `network_body` already refuses a
  body once the session has ended. Its message is `BODY_CLOSED`
  (`core/actions.py:80`): "no session is open in this workspace; a body lives
  only as long as its browser". `faults.NoSession` is a `ValueError`, so over
  HTTP it is a 400 and over MCP a tool error.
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
- **The refusal** is `names.retired_uri` (`names.py:224-233`). It rewrites any
  `session://x` to `workspace://x`, and is called from `mcp/show.py:118`,
  `mcp/mirror.py:173` and `http/files.py:183` (`parse_uri`, which `keep_file`
  and `upload_file` go through). A direct MCP `resources/read` of a retired URI
  is not refused, just not found. That is true today too.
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
    `spec/schemas.py`, `spec/builder.py` (`_mcp_tools`),
    `http/admin/files.py`, `http/admin/workspaces.py`.
  - The UI: `WorkspaceDetail.svelte`, `FilesPane.svelte` and their tests.
  - Docs: the skill's SKILL.md, README, AGENTS.md, and the wiki's `Files.md`,
    `Workspaces.md`, `Administration.md`, `Deployment.md`, `Actions.md`,
    `_Sidebar.md`, and the generated `list_downloads.md` and `list_files.md`.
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
6. **Proposed: `workspace://current` stays whole and keeps its URI and shape.**
   See *`current`*. Cost if wrong: a later split is additive, a new
   `session://current` beside it.
7. **Proposed: the new URIs are `session://downloads` and
   `session://downloads/{name}`.** No `files/` segment: Files is the
   workspace's, and the session has nothing else that would need a folder.
   Cost if wrong: a rename of two templates.
8. **Proposed: the no-session answer for downloads** is a `faults.NoSession`
   reading "no session is open in this workspace; a download lives only as long
   as the browser that took it". It is shaped like `BODY_CLOSED` and does not
   say "call open_session", because a new browser does not have the old one's
   downloads. The listing raises it too, instead of answering empty (ruling 3).
   The same sentence replaces "a download is read from a browser, and none is
   open" in `keep_file`, `upload_file` and the item read. Cost if wrong: a
   wording change.
9. **Proposed: the HTTP listing follows the URI:
   `GET /browser/downloads`** replaces `GET /files/downloads`. `/browser` is
   already the session's tree (`POST /browser` opens it, `GET /browser` is
   `workspace://current`). `PUT /files/{folder}/{name}/kept` stays as it is,
   with `downloads` still a valid `{folder}`: keeping lands *in* Files, and the
   path names where the file is kept from. The admin API
   (`/admin/workspaces/{key}/files/downloads`, the Files pane) is unchanged; it
   is an operator's view of one workspace and not a URI. Cost if wrong: one
   path, plus its OpenAPI entry.
10. **Proposed: Files stops listing downloads.**
    - `workspace://files` drops the downloads folder and its count, and its
      description names `session://downloads` once, as where the open
      browser's downloads are.
    - `downloads` stays a reserved name in Files (`RESERVED_IN_FILES`), so a
      `workspace://files/downloads/…` URI is always the moved one and can be
      refused (ruling 11) rather than read as a file.

    Cost if wrong: the reserved name could be freed later.
11. **Proposed: the refusals** (`names.retired_uri`, which becomes a table):

    | Given | Answer |
    |---|---|
    | `workspace://files/downloads` or `…/downloads/{name}` | "`…` is now `session://downloads[/{name}]`" |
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

Proposed: it stays whole, at `workspace://current` (ruling 6). The reasons:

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
sentence about capture changes: it says the buffer is the workspace's and
outlives the browser.

Considered and not proposed: nesting the browser's fields under a `session`
key (`null` when none is open). It would show the vocabulary in the JSON, but
it changes a shape that the UI, the OpenAPI document and agents read, and the
kept fields above still would not fit.

### Downloads

- **`http/files.py`.** `DOWNLOADS` leaves `FOLDER_URI` and `ITEM_URI` and gets
  `SESSION_DOWNLOADS = "session://downloads"` and its item template.
  - `uri_of` and `parse_uri` learn the new prefix. `parse_uri` still returns
    `(DOWNLOADS, name)`, so `keep_file`, `read_file` and `url_for` keep their
    branches.
  - `SHAPES`, `DESCRIPTION`, `FOLDER_DESCRIPTION` and `ITEM_DESCRIPTION` name
    the new URIs.
  - The root listing drops the folder (ruling 10), and `register` registers
    the two resources under their new URIs.
- **The listing with no browser** raises ruling 8's `NoSession` instead of
  answering `[]`. The admin's own listing (`http/admin/files.py`,
  `http/admin/workspaces.py`) is a separate path and keeps saying "no browser
  to have downloads at all" in its own shape.
- **`describe`'s `keep_with`** for a download reads
  `keep_file("session://downloads/<name>")`. It follows from `uri_of`.
- **`mcp/completions.py`:** `DOWNLOAD_NAMES` and its template key move.
- **`mcp/show.py`:** the downloads folder and item rows move to the
  `session://` URIs. Their component names (`folder`, `file`) do not change.
  `test_show_inventory`'s exemption for the Grid's downloads stays: an idle
  test workspace now gets an error, not an empty list.
- **`spec/builder.py`:** `_mcp_tools`'s `downloads` entry points
  `x-mcp-resource` at `session://downloads`. The path is `/browser/downloads`
  (ruling 9), tagged `browser`. `spec/schemas.py:898-899` names the new URI.
  The golden file is regenerated.

### The refusal

`names.retired_uri` becomes a short ordered table of `(old prefix, new prefix)`
pairs: `workspace://files/downloads` → `session://downloads` first, and then
`session://` → `workspace://` for anything not under `session://downloads`
(ruling 11). Its comment cites this spec beside the rename's ruling 5.
`RETIRED_SCHEME` goes, since `session://` is no longer retired as a whole.

### Words a model reads

Proposed answer to the issue's item 4: no sweep. "Session" already means the
live browser everywhere since the rename (its ruling 8). This change edits only
the sentences that:

- name a downloads URI: the tool docstrings in `mcp/tools.py`, `mcp/mirror.py`,
  `core/actions.py:965`, and the skill's SKILL.md and references;
- call the console or network "the browser's". They become the workspace's,
  kept for `capture.ttl` after the browser goes.

The handshake instructions list the schemes once (`mcp/tools.py:207`) and gain
`session://downloads`.

## Where it lands

- **Code:**
  - `names.py`, `http/files.py`, `mcp/completions.py`, `mcp/show.py`,
    `mcp/mirror.py`, `mcp/tools.py`, `mcp/resources.py` (the capture sentence
    of `DESCRIPTION`);
  - `core/actions.py`, `spec/builder.py`, `spec/schemas.py`, `routes.py`
    (`/browser/downloads`);
  - `faults.py` only if `NoSession` needs a second message constant.
- **The UI:** `ui/src`'s Files views take a listing entry's `uri` as given.
  Check that nothing builds `workspace://files/downloads` by hand
  (`WorkspaceDetail.svelte` has one hit), and update the test fixtures.
- **Generated:** `tests/golden/openapi.json`, and the wiki's tool and resource
  pages via `python scripts/generate_wiki.py`. `list_downloads.md` moves with
  its URI.
- **Wiki, hand-written:** `Files.md`, `Workspaces.md`, `Administration.md`,
  `Deployment.md`, `Actions.md`, `_Sidebar.md`. Earlier specs, plans and
  `docs/saga/` are not edited.
- **The skill:** `skills/selenium-flow/SKILL.md` (two hits) and any reference
  naming downloads.
- **README.md** (two hits) and **AGENTS.md**:
  - the `session://` paragraph under "Everything to read is a resource" narrows
    to ruling 11;
  - the vocabulary section gains one line: `session://` is what dies with the
    browser.
- **CHANGELOG** `[Unreleased]`, one line: `**BREAKING:** a browser's downloads
  are now \`session://downloads\` (and \`GET /browser/downloads\`);
  \`workspace://files/downloads\` is refused with the new spelling.`

## Tests (for the plan)

- `test_names.py`: each row of ruling 11's table, including that
  `session://downloads/x` is not refused and `session://files/x` still is.
- `test_file_sections.py`, `test_file_surfaces.py`, `test_kept_files.py`,
  `test_resources.py`:
  - a download's `uri` and `keep_with` use `session://downloads`;
  - the Files root has no downloads folder;
  - with no session, the listing, the item, `keep_file` and `upload_file` each
    give ruling 8's sentence (400 over HTTP).
- `test_show.py` / `test_show_inventory.py`: the moved rows. `show` on a
  `workspace://files/downloads` URI is refused with the new spelling.
- `test_surfaces.py` / `test_openapi.py`: `/browser/downloads` carries
  `x-mcp-resource: session://downloads`, and `/files/downloads` is gone.
- `test_wiki.py` and the golden file pass against regenerated output.
- No integration flow (AGENTS.md): nothing a person would see break escapes a
  unit test.

## Open

- Rulings 6-11 await Dr K.

## Out of scope

- Any change to capture's lifetime, or to `network_body` (it is a tool, and
  already says "no session is open in this workspace").
- Moving `flow://`, `secret://`, `skill://` or `ui://`.
- The resource-prefix setting for a merged gateway backend (ruling 12): recorded
  here, built only if selenium-flow is ever merged.
- The admin API's paths and the Files pane's layout (ruling 9).
- Rewriting saved flows (the rename's ruling 5).
