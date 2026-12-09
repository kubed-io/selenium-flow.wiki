# Resource Libraries Plan

> **History.** Built 2026-12-09 on `issue-280`. Drafted 2026-12-08 for #280, downstream of
> kubed-io/quick-mcp#176 (Epic 11, resource libraries, PR kubed-io/quick-mcp#189, held until a
> second caller uses it). The design is quick-mcp's [resource libraries design][design], §3.4;
> its requirements are quick-mcp's RES-1 to RES-15, GW-4, GW-5, GW-10, GW-11, GW-13, DLV-6
> and DLV-11. It absorbs #279 (kubed-mcp 0.11.0, which adds only `Inbox`): the pin moves from
> 0.10.2 straight to the release that carries Epic 11.
>
> **Built (2026-12-09, `issue-280`, 12c198b to 443e1de; the PR stays a draft until kubed-mcp
> releases Epic 11).** On kubed-mcp at quick-mcp `issue-176` 2527299 (Epic 11 with RES-22 to
> RES-25, #192's waiting reads and #198's namespace folders). What landed: the four libraries in
> `mcp/libraries.py`; the console and network narrowed by path; `FileSources`, one way to list and
> read files; six folders read by `_index.md` and `_index.json`, with rows carrying `_meta`; a
> file read with its own media type; `names.plain_uri` at `keep_file`, `read_file` and `show`; every
> model-facing text naming a folder by its index, held by
> `test_every_address_the_server_writes_reads_back_behind_a_prefix`. What differed from the plan:
> - The pin is a direct reference to quick-mcp 2527299 in all three lines, not a release range;
>   it becomes `>=X.Y.0,<X.(Y+1)` and #279 closes when Dr K releases Epic 11 (Decided 13, 20).
> - `failures.QUERY_REFUSED`, `query_refused` and `OWN_SCHEMES` were deleted at the pin, but the
>   Task 1 test stays: it asserts kubed-mcp's miss, `a library address takes no query` (RES-25).
> - Decided 12 and 17 were overtaken: quick-mcp #195 shipped in Epic 11, so kubed-mcp writes the
>   plugin schemes into tool text and descriptions too, and a `skill://` hint carries the prefix
>   in a result's text (R3, PLG-74). `structured_content` stays plain (Decided 18).
> - The `_meta` keys are flat, `io.kubed.selenium-flow/<name>` (`parameters`, `shared`, `tags`;
>   `content_type`, `size`, `link`), not one `io.kubed/selenium-flow` object: `io.kubed/` is
>   kubed-mcp's (RES-22). A flow row carries its tags too (FLOW-53).
> - `ResourceContent` and `ResourceResult` come through the `kubed.mcp` facade, not
>   `fastmcp.resources` (PROT-41).
> - The rows and descriptions of `resources/list` and `resources/templates/list` stay plain under
>   a prefix (RES-14), where the Found probe at a206d6e saw them prefixed; a gateway writes them.
> - A miss is `-32602` `Resource not found: '<uri>': <reason>`, where a 404 read was `-32002`, and
>   a 5xx in a hook is a bare `Internal server error`, so a downloads Grid failure loses its text
>   over MCP (SURF-50, ERR-13).
> - `show` takes the prefix off once, at the tool's entry, not in `row_for` and `_content`; its
>   folders are `show.register(folders=)`, keyed by address or by pattern, not a module-level
>   `FOLDERS`; it scrubs a folder with the secrets of the session that owns it (`scrubbed.owner`),
>   where it used the workspace's.
> - `test_scrub_coverage`'s surface `session://downloads` became `session://downloads/_index.json`,
>   and the loop reads every listed folder's `_index.json` (accepted: more coverage, not less).
>   `test_explorer` and `test_skill` expect `<uri>/_index.md` for a folder.
> - Completion of a library template is kubed-mcp's and matches by prefix; only `repair_flow`'s
>   `flow` keeps the substring match.
> - Goldens moved five times for this plan and once for kubed-mcp itself: #198 put a `uri` in the
>   `_meta` of agents/list cards and prompt rows (443e1de).
>
> The ids that hold it are SURF-16 to SURF-18, SURF-25, SURF-26, SURF-49, SURF-50, CAP-41,
> CAP-44, CAP-53, CAP-75, FILE-25, FILE-28, FILE-29, FILE-31, FLOW-17, FLOW-18, FLOW-26, FLOW-49,
> WS-44, WS-45, WS-49, WS-73, WS-79, WS-89, SITE-47, SITE-50, SEC-16, SEC-56, PLG-28, PLG-49,
> PLG-74, ACT-40, ERR-13, ERR-31 and PROT-41.

> **For agentic workers:** REQUIRED SUB-SKILL: Use
> skill://superpowers/subagent-driven-development/SKILL.md (recommended) or
> skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use
> checkbox (`- [ ]`) syntax for tracking.

**Goal:** selenium-flow's `workspace://`, `session://`, `flow://` and `secret://` are four
kubed-mcp resource libraries, so behind a gateway prefix (`sf+`) every address the server writes
(results, hints, descriptions, instructions, skills, listings) carries the prefix, and every
address a model copies back reads.

**Architecture:**
- **One module, four classes.** `mcp/libraries.py` declares `WorkspaceLibrary`, `SessionLibrary`,
  `FlowLibrary` and `SecretLibrary`. Their hooks call the functions today's `mcp.resource`
  closures call; the closures go. The server adds them in code with `mcp.add_library`.
- **Folders for listings of things you then read by name; items for views of state.** The six
  listings `completion/complete` answers or would answer for (flows, Files, its two folders, and
  both downloads) become collections, with rich rows: `Entry` extra data lands in each
  `_index.json` row's `_meta` (Decided 14). The rest stay fixed items and templates, with today's
  JSON.
- **The query goes into the path.** A library has no `{?…}` template, so the console's level and
  the network's filter and pages become path segments, and a query on a library address is a
  miss, kubed-mcp's for every library (Decided 19).
- **kubed-mcp writes the prefix.** Nothing here prefixes text by hand; three seams take it off:
  `keep_file(uri)`, `upload_file(file=)` and `show(uri)`.

**Tech Stack:** Python ≥ 3.11, kubed-mcp (quick-mcp `issue-176` at `a206d6e` until released),
FastMCP 4.2.7, pytest with `asyncio_mode = "auto"`, `tests/conftest.py`'s `over_http` (a prefix
only arrives over HTTP), `calling_as`, `reader` and `data_server`.

**Spec:** this repo's [surfaces](../specs/surfaces.md) SURF-16 to SURF-18, SURF-25 and SURF-26;
[capture](../specs/capture.md) CAP-41, CAP-44, CAP-53, CAP-75;
[workspace-files](../specs/workspace-files.md) FILE-25, FILE-28, FILE-29, FILE-31;
[saved-flows](../specs/saved-flows.md) FLOW-17, FLOW-18, FLOW-26, FLOW-49;
[workspaces-and-sessions](../specs/workspaces-and-sessions.md) WS-44, WS-45, WS-49, WS-73, WS-79,
WS-89; [site-data](../specs/site-data.md) SITE-47, SITE-50;
[secrets-and-scope](../specs/secrets-and-scope.md) SEC-16, SEC-56; [plugin](../specs/plugin.md)
PLG-74; [protocol](../specs/protocol.md) PROT-41. Task 8 amends them.

## Found (probed 2026-12-08 on `issue-280` at dd14445)

**Today, kubed-mcp 0.10.2,** a `data_server` over HTTP with `Sf-Resource-Prefix: sf+`,
`Sf-Resources: off` and `?workspace=probe`:
- `resources/read` of `sf+flow://flows`, `sf+flow://flows/probe`, `sf+workspace://current` and
  `sf+secret://secrets` each answer `Resource not found`; the plain spellings read. GW-4 takes a
  prefix off the plugin schemes only.
- Plain everywhere: the instructions (`flow://flows`, `secret://secrets`, `session://downloads`,
  `workspace://current`), nine tool descriptions (`open_session`, `network_body`,
  `save_site_data`, `frame`, `upload_file`, `write`, `keep_file`, `save_flow`, `run_flow`),
  `list_resources` rows, the text of `workspace://files`, and the refusal `flow://flows lists what
  there is`. The skills' own `skill://` addresses are the only ones prefixed (PLG-74).
- `completion/complete` for `flow://flows/{name}` offers `probe`; for `sf+flow://flows/{name}` it
  offers nothing.

**On quick-mcp `issue-176` at a206d6e** (installed from `git archive` into a scratch venv; the
same server, with the `flow://` resources skipped and a prototype `FlowLibrary` added: collection
`flows`, item `flows/{name}`, item `schema`):
- `sf+flow://flows/probe`, `sf+flow://flows/_index.md` and `sf+flow://schema` read.
  `_index.md` is `sf+flow://flows/probe: Probe it.` then `sf+flow://flows/{name}: One saved
  flow.`; `_index.json` rows carry `"uri": "sf+flow://flows/probe"`. Without a prefix both are
  plain.
- A bare `flow://flows` is the miss `flow://flows is a folder: read flow://flows/_index.md to list
  it.`
- The instructions, the `run_flow` and `save_flow` descriptions and the `list_resources` rows say
  `sf+flow://…`; `workspace://` stays plain, since it was not a library. The skills' text is
  written too: `FLOWS.md` says `sf+flow://flows` and `sf+flow://schema`, and `RESOURCES.md` every
  `flow://` row (RES-13, RES-7).
- Completion of `flow://flows/{name}` and of `sf+flow://flows/{name}` offers `probe` for `pr`, and
  nothing for `ob`: Epic 11 matches a prefix, SURF-25 a case-insensitive substring. The
  `repair_flow` prompt's completion went empty, because `completions.FLOW_NAMES` reads
  `flow://flows`, now a folder.
- An item hook's refusal keeps its text and status: `read_resource("flow://flows/nope")` says `no
  flow called 'nope' in probe or the shared library. flow://flows lists what there is.` A raised
  error is not a result, so its addresses stay plain under a prefix.
- **A library holds its whole scheme.** `add_library` of a `workspace` library is refused while
  `workspace://current` is still an `mcp.resource` (RES-5). Each scheme moves in one task.
- **No query.** `item("console{?level}")` is refused (`a path has no query or fragment`), and a
  read of `wsx://console?level=error` reaches the `console` hook with the query dropped: the hook
  cannot see it (`caller.query` is the HTTP request's), so it answers unfiltered.
- **No per-read media type.** An item hook returning `bytes` is served with the node's declared
  type (`application/octet-stream`). Returning a `ResourceContent(png, mime_type="image/png")` or
  a `ResourceResult` fails: `Error serializing to JSON`. Today a screenshot reads as `image/png`.
- **A folder hook cannot refuse with a reason.** Anything it raises but `NotFound` is logged at
  error and answered `Internal server error` (RES-8). SURF-16 says a switched-off section
  "answers a read with the reason".
- **A library template under no collection completes nothing** and never reaches the server's
  own handler (`Libraries.complete` returns `[]` for a library scheme).
- Literal beats template: `wsx://downloads/a.txt` reads the `downloads/{file}` item and
  `wsx://tester` the `{name}` item; `wsx://downloads/downloads/x` reads `{name}/downloads/{file}`
  (more literal characters).
- `_TakeThePrefix` is the fourth middleware, ahead of any the server adds, so `Scrubbed` and
  `failures` see the plain URI; `_WriteThePrefix` is added with the first library, after them.

**Baseline.** `ruff check .`: all checks passed. `pytest -q -p no:cacheprovider` on 0.10.2,
Python 3.14.10: **5756 passed, 29 skipped, 3 warnings**, 4 min 37 s. The same suite on
`issue-176` at a206d6e, Python 3.13.5: **5756 passed, 29 skipped**, 4 min 27 s: the 0.11 changes
and Epic 11 break nothing here before this plan starts.

## Decided

1. **Four libraries, added in code.** `kubed/selenium_flow/mcp/libraries.py` holds the classes;
   `server.py` builds each with what it reads and calls `self.mcp.add_library(...)` where
   `resources.register` is called today, after `add_plugin`. No entry point: every library needs
   the server's own objects, and an entry-point class is built by the container with none.
2. **Hooks ask `clients.caller()`.** Each hook takes kubed-mcp's `caller` (RES-3) and ignores it:
   `clients.caller()` carries the principal, the stdio library and a task's carried workspace,
   which `Caller` does not, and the tests already steer it with `calling_as`.
3. **What each address is.** `C` is a collection (a folder), `I` an item and `I*` an item with
   variables; there is no special. `ui://selenium-flow/component` stays `mcp.resource`.

   | Scheme | Path | Kind | Answers |
   |---|---|---|---|
   | `flow` | `flows` | C | one row per flow the caller can run |
   | `flow` | `flows/{name}` | I* | today's flow JSON |
   | `flow` | `schema` | I | today's document schema |
   | `secret` | `secrets` | I | today's catalogue JSON |
   | `workspace` | `current`, `site-data`, `console`, `network` | I | today's JSON |
   | `workspace` | `current/{part}`, `site-data/{site}`, `network/{id}` | I* | today's JSON |
   | `workspace` | `console/{level}`, `console/{level}/{pages}` | I* | the console narrowed |
   | `workspace` | `network/failed`, `network/xhr` | I | the network narrowed |
   | `workspace` | `network/{filter}/{pages}` | I* | the network narrowed, pages back |
   | `workspace` | `files`, `files/screenshots`, `files/recordings` | C | one row per file |
   | `workspace` | `files/{name}`, `files/screenshots/{name}` | I* | the file's bytes |
   | `workspace` | `files/recordings/{name}` | I* | today's recording entry JSON |
   | `session` | `downloads`, `{name}/downloads` | C | one row per download |
   | `session` | `downloads/{name}`, `{name}/downloads/{file}` | I* | the download's bytes |
   | `session` | `{name}` and `{name}/` + every `workspace` state path above | I* | today's JSON |

   Declaration order is the table's, so a tie of literal characters goes to the row above.
4. **Narrowing is a path.** `level` is `all`, `error` or `warn`; `filter` is `all`, `failed` or
   `xhr`; `pages` is 1 to 5, validated by today's `capture_views.check_*`, whose refusals name
   the path form. CAP-53's `see` is `workspace://console/error` or `workspace://network/failed`
   (`session://<name>/…` for another session). A query on an own-scheme address is a miss
   naming the address (Decided 19): kubed-mcp's, for every library, from the release that carries
   quick-mcp's RES rule; until the pin `failures` refuses it (Task 1) and Task 8 removes that
   refusal. No old form is redirected and `names.MOVED` gains nothing (one user, no backcompat).
5. **A folder row.** `Entry(path, name=<file or flow name>, description=…, mime_type=…,
   meta={…})`; the description text stays and the detail rides in `_meta` too (Decided 14), under
   the key quick-mcp's rule names, written here `io.kubed/selenium-flow`:
   - a flow: `flows/<name>`, its description, then ` Parameters: a, b.` when it declares any, then
     ` Shared.` when it comes from `global`; `application/json`; `meta` `{"parameters": [...],
     "shared": bool}`;
   - a file: `files/<quote(name)>` (or `files/<folder>/…`, `downloads/…`,
     `<session>/downloads/…`), `"<content_type>, <size> bytes. Link: <url>"`, the file's content
     type; `meta` `{"content_type": …, "size": …, "link": …}`. A file named `_index.md`,
     `_index.json` or `_manifest` is left out (an `Entry` refuses
     it), logged at debug; its link stays in the admin page.
6. **A folder that cannot be listed is a miss.** Files off, flows off, or a downloads folder with
   no session behind it: the collection hook returns `None`. The reason is still what the items
   and the tools say (`run_flow`, `keep_file`). `NotFound("reason")` from a collection or item hook
   carries its message into the miss (Decided 16), so SURF-16's "answers a read with the reason"
   stands, and a folder that cannot be listed raises `NotFound` with it.
7. **A binary item answers its file's type.** The item hooks for files, screenshots and downloads
   return `ResourceContent(data, mime_type=content_type(leaf))`, and declare
   `mime_type="application/octet-stream"` for the listing. kubed-mcp passes a hook's
   `ResourceContent` or `ResourceResult` through as given (Decided 15), so a screenshot stays
   `image/png`.
8. **Three arguments take the prefix off.** `names.plain_uri(uri: str) -> str` is
   `gateway.unprefixed(uri, gateway.prefix())`, applied first in `keep_file`, in `read_file` (so
   `upload_file(file=)` and a flow step alike) and in `show.row_for`. `show` stops refusing a
   prefixed address.
9. **`show` draws a folder from its data.** For the six folder addresses `show` calls the function
   the hook used to call (`api.catalogue`, `FileSources.listing`), through
   `workspaces.scrubbed(caller.named, …)` as `save_flow` does, and draws today's component. Its
   `VIEWS` rows and the Svelte views are unchanged but for the narrowed forms (Task 1).
10. **Completion is Epic 11's for templates.** `completions.TEMPLATES` loses each row as its
    scheme moves and is deleted with the last; the handler keeps `PROMPTS`, and `FLOW_NAMES` reads
    `api.catalogue` directly. SURF-25's substring match becomes a prefix match; a site name and a
    `session://{name}/downloads/{file}` name complete too, for free.
11. **Text names a folder by its index.** Every `flow://flows`, `workspace://files`,
    `workspace://files/<folder>`, `session://downloads` and `session://<name>/downloads` that a
    model is told to read becomes `…/_index.md`; `where_linked` says `Read <folder>/_index.md for
    this file's link`. Structured `uri` fields keep the folder's address.
12. **`skill://` hints stay plain** (PLG-74, quick-mcp GW-10): `_WriteThePrefix` writes library
    schemes only. Filed apart, not in #280 (Decided 17).
13. **The dependency.** `pyproject.toml` keeps `>=0.10.2,<0.11` until the release; development and
    review run against `issue-176` installed into the venv only (Global Constraints), plus
    quick-mcp's `library-gaps` branch for Decided 14 to 16 and 19 until they land on it. After the
    release that carries Epic 11 and those gaps, `X.Y.0`, the three pins read `>=X.Y.0,<X.(Y+1)`
    and #279 closes as superseded. That release is Dr K's call.
14. **Folders, with rich rows.** Dr K, 12-09. The six listings are Epic 11 library folders, and
    quick-mcp's `Entry` gains extra data (`meta`) that lands in each `_index.json` row's `_meta`
    (and `resources/directory/read`), so a flow's parameters and shared flag, and a file's content
    type, size and link, survive. Decided 5 keeps the description text and carries the detail in
    `_meta` too. A bare read of a folder address stays the miss that names `<uri>/_index.md`
    (quick-mcp SKL-18, SEP-2640), so Decided 11 stands.
15. **A hook's own media type.** Dr K, 12-09. kubed-mcp passes a hook's `ResourceContent` or
    `ResourceResult` through as given, so a screenshot stays `image/png`; a quick-mcp change before
    #189. Decided 7 holds without its fallback.
16. **A refusal with a reason.** Dr K, 12-09. `NotFound("reason")` carries its message into the
    miss, not `Internal server error`; a quick-mcp change. Decided 6 keeps SURF-16's "answers a
    read with the reason".
17. **`skill://` hints in tool text.** Dr K, 12-09. Filed separately in quick-mcp, not in #280
    (Decided 12).
18. **`structured_content` stays plain** under a prefix. Dr K, 12-09. Accepted as RES-14
    specifies (Review Focus 5).
19. **A query on a library address.** Dr K, 12-09. A miss for every library, except a query the
    item declares, as `?wait=` (quick-mcp #192). selenium-flow's own refusal (Decided 4) becomes
    kubed-mcp's; the path-narrowing stays.
20. **#279 is absorbed.** Dr K, 12-09. The pin goes straight to the Epic 11 release (Decided 13).

## Global Constraints

- **Python 3.11 floor.** `from __future__ import annotations` in every new module.
- **Baseline:** see Found. A task's count only goes up from **5756 passed, 29 skipped** on
  `issue-176`, by the tests the plan has added, less those a task deletes by name.
- **Set-up, once per worktree:**
  `uv venv .venv && uv pip install --python .venv/bin/python -e ".[test]"`, then
  `uv pip install --python .venv/bin/python "kubed-mcp[tasks,store,telemetry] @
  git+https://github.com/kubed-io/quick-mcp@a206d6e4bc16c5754a6a97553feba9add8e05866"`. Never edit
  the pins for it, never `uv run` or `uv sync`, and never install from the quick-mcp worktrees.
  When `issue-176` moves (its cleanup branch merges), reinstall at the new head and rerun.
- **The checks every task ends with:** `.venv/bin/ruff check .` and
  `.venv/bin/python -m pytest -q -p no:cacheprovider`. The unit suite uses `FakeRedis`, so it
  needs neither the shared test Redis nor a Grid; never flush the shared test Redis if a run
  points at it.
- **The PR stays a draft** until the release: CI installs the pinned 0.10.2 and would fail.
  Task 8's last step pins, then the PR image is built and QA'd before merge.
- **Goldens** (`tests/golden/`) move only for a change this plan means. Regenerate with
  `GOLDEN_UPDATE=1 .venv/bin/python -m pytest`, read the diff, and commit it alone:
  `test: regenerate goldens for <what> (#280)`.
- **AGENTS.md binds:** `mcp/tools.py` and `mcp/instructions.py` change only where a description
  names an address this plan moves. `test_surfaces`, `test_boundaries`, `test_scrub_coverage`,
  `test_show_inventory` and `test_wiki` are fixed in the code, never in the assertion.
- **Public repo:** invented names only (`probe`, `tester`, `sf+`, `example.com`).
- Commits are signed (`git commit -S`), stage exact paths (never `-a`, `git add -A` or `.`), and
  end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. A change under `docs/` is a
  commit in the wiki on its `issue-280` branch, then a commit of the `docs` pointer.

## File map

Under `kubed/selenium_flow/`:
- `mcp/libraries.py` (new): the four libraries.
- `mcp/resources.py`: `register` is deleted; the descriptions, `where_linked`, `site_listing` and
  `one_site` stay.
- `http/files.py`: `FileSources` (the lifted closures); its `mcp.resource` calls go; `keep_file`
  and `read_file` take the prefix off.
- `flows/api.py`: its three `mcp.resource` calls go; its refusals name `flow://flows/_index.md`.
- `secrets.py`: its `mcp.resource` call goes.
- `workspace/calls.py`, `workspace/sessions.py`, `capture/views.py`: the path forms.
- `mcp/failures.py`: refuses an own address with a query.
- `mcp/completions.py`: the template rows go; `FLOW_NAMES` reads the catalogue.
- `mcp/show.py`: the narrowed forms, `FOLDERS`, prefixed addresses.
- `names.py`: `plain_uri`. `server.py`: four `add_library` calls.
- `mcp/instructions.py`, the descriptions in `mcp/tools.py`, and `plugin/`: Task 7's text.

Tests: `tests/test_libraries.py` (new: the gateway-facing properties), and as each task says
`test_capture_resources.py`, `test_capture_hint.py`, `test_resources.py`, `test_flowapi.py`,
`test_file_folders.py`, `test_show.py`, `test_show_inventory.py`, `test_sub_sessions_reading.py`.

Docs (Task 8): the spec files, `CHANGELOG.md`, `Ledger.md`, and then `pyproject.toml`.

## Review Focus

1. **A prefixed read of another session's state is scrubbed with that session's secrets.**
   `Scrubbed._owner` parses the URI; if it ever saw `sf+session://tester/…` it would pick the
   wrong browser's values. Task 5 pins it.
2. **A model pastes a prefixed address into an argument.** `keep_file("sf+workspace://files/
   screenshots/a.png")`, the `keep_with` text a listing writes, `upload_file(file=…)` and
   `show(uri)` all take it as the plain address. Task 6 pins each.
3. **An old hint with a query is never answered unfiltered.** `workspace://console?level=error`
   from a cached skill or result is a miss naming the address, prefixed or not (Decided 19).
   Task 1 until the pin.
4. **A file whose name is kubed-mcp's (`_index.md`) or needs escaping (a space, `%`, `é`)** does
   not break its folder: the row is left out or its path is quoted, and the quoted path reads and
   completes. Task 3 and Task 4.
5. **Text and structure disagree under a prefix.** A result's text says `sf+flow://flows/x` while
   its `structured_content` keeps `flow://flows/x` (RES-14). A client that hands the model
   `structuredContent` gets the plain one. Task 6 pins the split as specified; Decided 18.

---

### Task 1: The console and network narrow by path (CAP-44, CAP-53, WS-73)

On today's `mcp.resource`, so this task stands without Epic 11.

**Files:**
- Modify: `kubed/selenium_flow/mcp/resources.py:139-168,205-242`,
  `kubed/selenium_flow/workspace/calls.py:72-73`, `kubed/selenium_flow/workspace/sessions.py:88`,
  `kubed/selenium_flow/capture/views.py` (`check_level`, `check_filter`, `check_pages` wording),
  `kubed/selenium_flow/mcp/failures.py`, `kubed/selenium_flow/mcp/show.py:86-110`
- Test: `tests/test_capture_resources.py`, `tests/test_capture_hint.py`, `tests/test_show.py`,
  `tests/test_resources.py`

**Interfaces:**
- Produces: the paths of Decided 3's console and network rows, both schemes (the refusal in
  `failures` is interim: kubed-mcp's miss replaces it at the pin, Decided 19);
  `calls.SEE_ERRORS = "workspace://console/error"`, `calls.SEE_FAILED =
  "workspace://network/failed"`; `failures.QUERY_REFUSED` (the sentence of Decided 4).

- [ ] **Step 1: Write the failing tests.**
  - `test_capture_resources.py`: `test_the_console_narrows_by_a_segment` (`workspace://console/
    error` holds only errors, `…/warn` only warnings, `…/all` everything);
    `test_pages_are_a_second_segment` (`workspace://console/all/2` reaches the page before);
    `test_the_network_narrows_by_failed_and_xhr`; `test_a_request_id_is_still_a_request`
    (`workspace://network/<id>` of a captured request is that request);
    `test_a_session_narrows_the_same` (`session://tester/console/error`,
    `session://tester/network/failed`, `session://tester/network/all/2`);
    `test_a_bad_level_or_page_names_the_values` (`…/console/loud`, `…/console/all/9`: invalid
    params naming `all, error, warn` and `1 to 5`).
  - `test_capture_hint.py`: `test_see_names_the_path_form`: with errors, `see ==
    "workspace://console/error"`; without, `"workspace://network/failed"`; acted in session
    `tester`, `"session://tester/console/error"`.
  - `test_resources.py`: `test_an_own_address_with_a_query_is_refused` (parametrized over
    `workspace://console?level=error`, `session://tester/network?filter=failed`,
    `flow://flows?x=1`): `read_resource` fails with `QUERY_REFUSED` and nothing is read.
  - `test_show.py`: `test_show_draws_a_narrowed_console` (`show("workspace://console/error")`
    draws `console`).
- [ ] **Step 2: Run them:** `.venv/bin/python -m pytest -q tests/test_capture_resources.py
  tests/test_capture_hint.py tests/test_resources.py tests/test_show.py -k "segment or pages or
  narrow or request_id or bad_level or path_form or query or narrowed"`. Expected: FAIL (no such
  resource; `see` has a query).
- [ ] **Step 3: Implement.** Replace each `{?level,pages}` and `{?filter,pages}` template with
  Decided 3's rows, fixed forms registered before `network/{id}`; pass the segments to
  `workspaces.captured` as today's keywords. `sessions.pointer`'s docstring example becomes
  `console/error`. `failures` refuses before `call_next` when the URI's scheme is one of the four
  and it has a `?`. `show.VIEWS`' console and network patterns match the path forms and no query.
  Rewrite the four console and network descriptions in `resources.py` for the path forms.
- [ ] **Step 4: Run the checks.** Expected: all pass; old-form tests that asserted a query read
  are rewritten to the path form in this step, each named in the commit body.
- [ ] **Step 5: Commit** `feat: narrow the console and network by path, not query (#280)`; then
  the goldens, if any moved, in their own commit.

### Task 2: `flow://` and `secret://` are libraries (FLOW-17, FLOW-18, SEC-16, SURF-25)

**Files:**
- Create: `kubed/selenium_flow/mcp/libraries.py`, `tests/test_libraries.py`
- Modify: `kubed/selenium_flow/flows/api.py:348-380` (and its two `flow://flows lists` refusals),
  `kubed/selenium_flow/secrets.py:692-699`, `kubed/selenium_flow/server.py:478`,
  `kubed/selenium_flow/mcp/completions.py`, `kubed/selenium_flow/mcp/show.py`
- Test: `tests/test_libraries.py`, `tests/test_flowapi.py`, `tests/test_resources.py`

**Interfaces:**
- Produces: `FlowLibrary(store, schemas: api.Schemas)` with `flows(caller) -> list[Entry] |
  None`, `flow(caller, name) -> dict`, `schema(caller) -> dict`; `SecretLibrary(catalogue)` with
  `secrets(caller) -> dict`; `libraries.flow_entry(summary: dict) -> Entry` (Decided 5, with its
  `meta`, Decided 14);
  `show.FOLDERS: dict[str, Callable[[Caller], dict]]`, keyed by folder address, the data `show`
  draws for it.

- [ ] **Step 1: Write the failing tests** in `tests/test_libraries.py` (a `prefixed` fixture:
  `over_http(data_server, {"Sf-Resource-Prefix": "sf+"}, {"workspace": NAMED})`):
  - `test_a_flow_reads_behind_the_prefix`: after `save_flow("probe", …)`,
    `sf+flow://flows/probe` and `flow://flows/probe` read the same JSON.
  - `test_the_flows_index_names_each_flow_prefixed`: `sf+flow://flows/_index.md` has the line
    `sf+flow://flows/probe: Probe it. Parameters: email.` and the template line
    `sf+flow://flows/{name}: …`; without the prefix both are plain.
  - `test_the_bare_flows_folder_names_its_index`: `flow://flows` fails naming
    `flow://flows/_index.md`.
  - `test_a_secret_listing_reads_behind_the_prefix`: `sf+secret://secrets` reads the catalogue.
  - `test_flow_names_complete_behind_the_prefix`: `complete(ref sf+flow://flows/{name}, "pr")`
    offers `probe`.
  - `test_show_draws_the_flows_folder`: `show("flow://flows")` draws `flows` with today's data.
  - In `tests/test_flowapi.py`, `test_a_missing_flow_points_at_the_index`: the refusal names
    `flow://flows/_index.md`.
- [ ] **Step 2: Run** `.venv/bin/python -m pytest -q tests/test_libraries.py tests/test_flowapi.py
  -k "flow or secret"`. Expected: FAIL (`Resource not found: 'sf+flow://…'`).
- [ ] **Step 3: Implement** the two classes; delete the four `mcp.resource` registrations; add both
  libraries in `server.py`; drop `TEMPLATES`' `flow://flows/{name}` row and read `FLOW_NAMES`
  from `api.catalogue(store, clients.caller().library)`; add `show.FOLDERS["flow://flows"]`.
  With no flow store, `flows` returns None and `flow` raises today's refusal (Decided 6).
  `test_resources.py::test_a_person_picking_a_flow_is_offered_the_names_they_can_read` covers
  both completions: it fails after the move (its prompt half reads a folder) until `FLOW_NAMES`
  reads the catalogue, and then passes unchanged, since its `log` is a prefix of both names.
- [ ] **Step 4: Run the checks.** Expected: all pass.
- [ ] **Step 5: Commit** `feat: flow:// and secret:// are resource libraries (#280)`; goldens
  apart.

### Task 3: `FileSources`, one way to list and read files (FILE-25, FILE-28)

A refactor and one new function, so Task 4 and Task 5 have hooks to call. No address changes.

**Files:**
- Modify: `kubed/selenium_flow/http/files.py:705-880`
- Test: `tests/test_file_folders.py`

**Interfaces:**
- Produces, in `files.py`: `@dataclass(frozen=True) class FileSources` (`actions`, `workspaces`,
  `store`, `token: str | None`, `base: str`, `mount: str`, `ttl: int`) with
  `listing(caller, which: str, named: str | None = None) -> dict` (today's `root` or `folder`
  JSON), `entries(caller, which: str, named: str | None = None) -> list[Entry] | None` (Decided
  5 and 6, rows with `meta`), `read(caller, which: str, name: str, named: str | None = None) ->
  ResourceContent |
  dict` (bytes with the file's type, or a recording's entry).

- [ ] **Step 1: Write the failing tests:** `test_a_file_row_says_type_size_and_link` (one kept
  `a b.png`: `Entry("files/a%20b.png", name="a b.png", description="image/png, 4 bytes. Link:
  <url>", mime_type="image/png", meta={"io.kubed/selenium-flow": {"content_type": "image/png",
  "size": 4, "link": <url>}})`); `test_a_file_named_like_an_index_is_left_out` (a kept
  `_index.md` beside `a.txt`: one entry); `test_files_off_lists_none` (no store: `None`);
  `test_downloads_without_a_session_list_none`.
  `test_a_flow_row_carries_parameters_and_shared_in_meta` (in `test_libraries.py`: a shared flow
  with `email`: `flow_entry` meta has `parameters` `["email"]` and `shared` true).
- [ ] **Step 2: Run** `.venv/bin/python -m pytest -q tests/test_file_folders.py -k "row or index
  or off or without"`. Expected: FAIL (`FileSources` undefined).
- [ ] **Step 3: Implement** by lifting `_listed`, `_session`, `_named`, `_entry`, `_item_resource`,
  `recording_resource` and `session_download_resource` into methods; the registered closures
  call them until Task 4 and Task 5 delete them.
- [ ] **Step 4: Run the checks.** Expected: all pass, no other test changed.
- [ ] **Step 5: Commit** `refactor: FileSources lists and reads files for every surface (#280)`.

### Task 4: `workspace://` is a library (WS-44, WS-45, SITE-47, CAP-41, FILE-29, FILE-31)

**Files:**
- Modify: `kubed/selenium_flow/mcp/libraries.py`, `kubed/selenium_flow/mcp/resources.py`
  (`register`'s workspace half goes), `kubed/selenium_flow/http/files.py` (its `workspace://`
  `mcp.resource` calls go), `kubed/selenium_flow/server.py`, `kubed/selenium_flow/mcp/
  completions.py`, `kubed/selenium_flow/mcp/show.py` (`FOLDERS` for the three file folders)
- Test: `tests/test_libraries.py`, `tests/test_resources.py`, `tests/test_show_inventory.py`

**Interfaces:**
- Consumes: `FileSources` (Task 3); `site_listing`, `one_site`, `Workspaces.describe`,
  `describe_part`, `captured`.
- Produces: `WorkspaceLibrary(workspaces, files: FileSources)`, one hook per Decided 3 row.

- [ ] **Step 1: Write the failing tests** in `tests/test_libraries.py`:
  `test_the_workspace_reads_behind_the_prefix` (parametrized: `sf+workspace://current`,
  `…/current/url`, `…/site-data`, `…/console/error`, `…/network/failed`,
  `…/files/_index.md` each reads as its plain form does);
  `test_the_files_index_links_each_file` (one kept file: its `_index.md` line is
  `sf+workspace://files/a.txt: text/plain, 3 bytes. Link: http…`, and the folders' rows
  `sf+workspace://files/screenshots` and `…/recordings` follow);
  `test_a_screenshot_reads_as_an_image` (`resources/read` of `workspace://files/screenshots/
  s.png` is a blob typed `image/png`; Decided 7); `test_a_quoted_file_name_reads_and_completes`
  (`a b.txt`: `workspace://files/a%20b.txt` reads, completion of `workspace://files/{name}` for
  `a` offers `a%20b.txt`); `test_the_workspace_text_carries_the_prefix` (`sf+workspace://files`'s
  `_index.json` rows and a site-data listing's `uri` fields say `sf+workspace://…`).
  In `tests/test_resources.py`, `test_where_linked_names_the_listing_that_holds_the_link` now
  expects `workspace://files/_index.md`.
- [ ] **Step 2: Run** `.venv/bin/python -m pytest -q tests/test_libraries.py -k workspace or files
  or screenshot or quoted`. Expected: FAIL.
- [ ] **Step 3: Implement** `WorkspaceLibrary`; delete every `mcp.resource` under `workspace://`;
  add it in `server.py`; drop `TEMPLATES`' two file rows; add `show.FOLDERS` for
  `workspace://files`, `…/screenshots` and `…/recordings`. Every node's `description` is the
  constant `resources.py` or `files.py` holds today. Update `test_show_inventory.FORMS` for the
  path forms (Task 1) only if Task 1 left them; it holds the served forms, not their kind.
- [ ] **Step 4: Run the checks.** Expected: all pass.
- [ ] **Step 5: Commit** `feat: workspace:// is a resource library (#280)`; goldens apart.

### Task 5: `session://` is a library (WS-49, WS-73, WS-79, WS-89, SITE-50, CAP-75)

**Files:**
- Modify: `kubed/selenium_flow/mcp/libraries.py`, `kubed/selenium_flow/mcp/resources.py`
  (`register` is deleted), `kubed/selenium_flow/http/files.py`, `kubed/selenium_flow/server.py`,
  `kubed/selenium_flow/mcp/completions.py` (`TEMPLATES` deleted), `kubed/selenium_flow/mcp/
  show.py`
- Test: `tests/test_libraries.py`, `tests/test_sub_sessions_reading.py`

**Interfaces:**
- Produces: `SessionLibrary(workspaces, files: FileSources)`. A `{name}` hook resolves the session
  as `resources._named` does today and raises `faults.NotFound` (an item) or returns None (a
  folder) for a name with no session.

- [ ] **Step 1: Write the failing tests:** `test_a_session_reads_behind_the_prefix`
  (`sf+session://tester`, `…/console/error`, `…/site-data`, `…/downloads/_index.md`);
  `test_a_prefixed_session_read_is_scrubbed_with_that_sessions_secrets` (Review Focus 1: a
  secret typed in `tester` appears in its captured request; `sf+session://tester/network/<id>`
  shows `•••`, as the plain read does); `test_a_named_download_completes_in_its_session`
  (completion of `session://{name}/downloads/{file}` with `name=tester` offers its file);
  `test_a_session_with_no_browser_is_not_found` (`sf+session://ghost` is not found, and its
  `downloads/_index.md` a miss).
- [ ] **Step 2: Run** `.venv/bin/python -m pytest -q tests/test_libraries.py -k session`.
  Expected: FAIL.
- [ ] **Step 3: Implement** `SessionLibrary`; delete `resources.register` and the remaining
  `mcp.resource` calls in `files.py`; add it in `server.py`; delete `TEMPLATES` and keep the
  prompt branch; add `show.FOLDERS` for `session://downloads` and the named form.
- [ ] **Step 4: Run the checks.** Expected: all pass.
- [ ] **Step 5: Commit** `feat: session:// is a resource library (#280)`; goldens apart.

### Task 6: An argument takes the prefix off; a hint carries it (SURF-26, WS-52, FLOW-26)

**Files:**
- Modify: `kubed/selenium_flow/names.py`, `kubed/selenium_flow/http/files.py` (`keep_file`,
  `read_file`), `kubed/selenium_flow/mcp/show.py` (`row_for`, `_content`)
- Test: `tests/test_libraries.py`

**Interfaces:**
- Produces: `names.plain_uri(uri: str) -> str` (Decided 8).

- [ ] **Step 1: Write the failing tests:** `test_keep_file_takes_a_prefixed_address` (a screenshot
  kept as `sf+workspace://files/screenshots/s.png` lands in Files); `test_upload_file_takes_a_
  prefixed_download` (`upload_file(file="sf+session://downloads/a.txt")` with a `ScriptedDriver`
  uploads it); `test_show_draws_a_prefixed_address` (`show("sf+flow://flows/probe")` draws
  `flow`); `test_a_hint_carries_the_prefix_in_text_only` (Review Focus 5: a `navigate` with a
  `ScriptedDriver` onto a page a saved flow's `sites` names; the result's text has
  `sf+flow://flows/probe`, `structured_content["flows_here"][0]["uri"]` is `flow://flows/probe`).
- [ ] **Step 2: Run** `.venv/bin/python -m pytest -q tests/test_libraries.py -k "prefixed or
  hint"`. Expected: FAIL (`keep_file` refuses the address; `show` refuses it).
- [ ] **Step 3: Implement** `plain_uri` and call it first in the three places.
- [ ] **Step 4: Run the checks.** Expected: all pass.
- [ ] **Step 5: Commit** `feat: an address a model copies back with a prefix reads (#280)`.

### Task 7: The text a model reads names the new forms (PLG-74, SURF-18)

**Files:**
- Modify: `plugin/skills/driving-a-browser/references/RESOURCES.md`, `FILES.md`,
  `TROUBLESHOOTING.md`, `WORKSPACES.md`, `INTERACTION.md`; `plugin/skills/building-flows/
  references/FLOWS.md`; `plugin/skills/signing-in/references/SECRETS.md`, `SITE_DATA.md`;
  `plugin/commands/build_flow.md`, `repair_flow.md`; `plugin/agents/explorer.md`;
  `kubed/selenium_flow/mcp/instructions.py`; the descriptions in `mcp/tools.py`,
  `http/files.py` and `flows/api.py` that name a folder or a query form
- Test: `tests/test_libraries.py`

- [ ] **Step 1: Write the failing test** `test_every_address_the_server_writes_reads_back_behind_
  a_prefix`: over `prefixed`, with one flow, one kept file and a `ScriptedDriver` session
  `tester` holding a download, collect every `workspace://`, `session://`, `flow://` and
  `secret://` address in the instructions, every tool description, `list_resources`, each skill
  file and each `_index.md`; fill `{name}` `probe`, `{file}` and `{name}` of files from the
  fixtures, `{level}` `error`, `{filter}` `failed`, `{pages}` `2`, `{part}` `url`, `{site}` and
  `{id}` from the captured fixtures. Assert each starts `sf+` and reads, and that none names a
  bare folder or holds a `?`.
- [ ] **Step 2: Run** it. Expected: FAIL, listing the plain and bare-folder addresses left.
- [ ] **Step 3: Implement** Decided 11 in each file the failure lists; `RESOURCES.md`'s table
  lists the path forms and each folder's `_index.md`. No `skill://` address changes (Decided 12).
- [ ] **Step 4: Run the checks**, then `GOLDEN_UPDATE=1 .venv/bin/python -m pytest`, read the
  diff (descriptions and plugin digests only), and run the checks again.
- [ ] **Step 5: Commit** `docs: the skills and descriptions name folders by their index (#280)`,
  then `test: regenerate goldens for the new address forms (#280)`.

### Task 8: The spec, the changelog, the history, and the pin

**Files:**
- Modify (wiki, `issue-280`): the spec files under Spec above; `superpowers/plans/Ledger.md`;
  this plan's History. Modify (repo): `CHANGELOG.md`, then after the release `pyproject.toml`.

- [ ] **Step 1: The spec.** New rows: SURF-49 (the four schemes are kubed-mcp resource
  libraries, Decided 1 and 3, quick-mcp RES-2 to RES-14) and SURF-50 (a query on an own address is a
  miss, kubed-mcp's, Decided 4 and 19). Amend SURF-16 (the scheme list, folders, Decided 6),
  SURF-17, SURF-18
  (`_index.md`), SURF-25 (prefix match, the new templates), SURF-26 (folders drawn from data,
  prefixed addresses), CAP-41, CAP-44, CAP-53, CAP-75 (path forms), FILE-25, FILE-28, FILE-29,
  FILE-31 (folders, rows with `_meta`, media types, Decided 7 and 14), FLOW-17, FLOW-18, FLOW-26,
  FLOW-49,
  WS-44, WS-45, WS-49, WS-73, WS-79, WS-89, SITE-47, SITE-50, SEC-16, SEC-56, and PLG-74 (library
  schemes are written everywhere; `skill://` hints stay plain). PROT-41 waits for Step 4.
- [ ] **Step 2: `CHANGELOG.md` `[Unreleased]`:**
  - `**BREAKING:** the console and network narrow by path: workspace://console/error,
    workspace://network/failed, …/all/2; an address with a query is refused (#280).`
  - `**BREAKING:** flow://flows, workspace://files and its folders, and the downloads are folders:
    read <folder>/_index.md (#280).`
  - `Behind a gateway prefix, every workspace://, session://, flow:// and secret:// address the
    server writes carries it, and reads (#280).`
- [ ] **Step 3: History.** This plan's header gains what shipped and what differed; `Ledger.md`
  gains a `2026-12-xx Resource libraries` entry naming #280, its PR, #279 absorbed, and the
  requirement ids. Commit in the wiki: `docs: spec and history for resource libraries (#280)`;
  push the wiki branch; commit the pointer and `CHANGELOG.md`.
- [ ] **Step 4: After Dr K releases Epic 11, pin to it.** Remove `failures.QUERY_REFUSED`
  and its Task 1 test: kubed-mcp's miss replaces them (Decided 19). In `pyproject.toml`, the three
  `kubed-mcp[tasks]`, `[store]` and `[telemetry]` lines become `>=X.Y.0,<X.(Y+1)` for that
  release (expected `>=0.12.0,<0.13`); PROT-41 says the same. Reinstall from PyPI, run the checks,
  commit `deps: kubed-mcp X.Y.0, resource libraries (#280, closes #279)`, mark the PR ready,
  build the PR image and QA it before merge.

## Self-review

- **Coverage.** RES-2 to RES-5 (Tasks 2, 4, 5), RES-7 (Task 7's skill files), RES-8 and RES-9
  (folders, Tasks 2 to 5), RES-12 (completion, Tasks 2, 4, 5), RES-13 and RES-14 (Tasks 2 to 7),
  GW-4 and GW-11 (`plain_uri`, Task 6), DLV-6 and DLV-11 (Task 7's sweep). Not used: RES-6,
  RES-10, RES-11, RES-15 (see the table below).
- **Steps.** Each test names its fixture data and its assertion; each code step names the
  function, its file and the values Decided pins.
- **Types.** `FileSources.entries` and `flow_entry` return `Entry`; every folder hook returns
  `list[Entry] | None`; item hooks return `dict`, `bytes` or `ResourceContent` (Decided 15).
- **Review Focus.** Each line has its test: 1 in Task 5, 2 in Task 6, 3 in Task 1, 4 in Tasks 3
  and 4, 5 in Task 6.
- **Proportion.** Eight tasks over about 32 addresses; no code body is written out.

## What selenium-flow uses from Epic 11

Under Decided 3 and 14: folders, with rich rows, for the six listings.

| Epic 11 feature | Used | Why |
|---|---|---|
| `Library`, `collection`, `item`, `Entry`, `NotFound` (RES-2, RES-3) | yes | four schemes |
| `mcp.add_library(instance)` (RES-4) | yes | hooks need the server's objects |
| Entry-point group `resources.<project>.kubed.io` (RES-4) | no | its class is built bare |
| `Entry(meta=)` into a row's `_meta` (Decided 14; quick-mcp gap) | yes | flow and file detail |
| A hook's `ResourceContent`, as given (Decided 15; quick-mcp gap) | yes | `image/png` screenshots |
| `NotFound("reason")` into the miss (Decided 16; quick-mcp gap) | yes | a folder's reason |
| A query on a library address is a miss (Decided 19; quick-mcp gap) | yes | replaces `failures`' refusal |
| `Caller`'s fields (RES-3) | no | `clients.caller()` knows more |
| Reserved schemes; `mcp.resource` refusing them (RES-5) | yes | a scheme moves whole |
| Two libraries on one scheme refused (RES-6) | no | four distinct schemes |
| Plugin and library share the gateway form (RES-7) | yes | five skills name these |
| Folders: `_index.md`, `_index.json`, bare-folder miss (RES-8) | yes | six listings |
| `resources/directory/read`, `io.kubed/resources` (RES-8) | served only | no client here asks |
| Listing from declarations, templates listed (RES-9) | yes | `test_show_inventory` |
| `special()` | no | no `_`-named entry |
| Unlisted specials (RES-10) | no | no read has an effect |
| `resource_link` (RES-11) | no | results carry `uri` fields |
| Completion from a collection (RES-12) | yes | replaces `TEMPLATES` |
| GW-4 for library schemes (RES-13) | yes | the issue itself |
| GW-5 on hook text and indexes (RES-13) | yes | `uri` fields in listings |
| Tool text and descriptions written (RES-14) | yes | `see`, `flows_here` |
| DLV-6 rows, DLV-11 instructions under a prefix | yes | VS Code; instructions |
| `gateway.unprefixed`, `prefix()` with libraries (GW-11) | yes | Task 6's arguments |
| `gateway.prefixed` by hand (GW-11) | no | kubed-mcp writes it all |
| Resources page, `python -m kubed.mcp.docs` (RES-15) | no | the wiki has its generator |
| `Inbox.peek`, `Inbox.pending` (QUE-13, QUE-14) | no | Hotline's |
| The resolved client (#175, same branch) | no new use | passes unchanged |

Why, where a cell is short: the entry-point class is built by the container with no arguments,
and every library here needs the workspaces, the store and the token. `clients.caller()` carries
the principal, the stdio library and a task's carried workspace, which `Caller` does not. The
directory read is bound by the plugin's extension already and answers library folders too; no
client of selenium-flow is known to call it. `RESOURCES.md` is the model's page of addresses, and
`scripts/generate_wiki.py` writes the wiki's.

## Also for #281

#281 (control without `await_control`) builds on this plan. It needs from #280:
- a `session://{name}/{part}` template, so another session's `control` part reads;
- `workspace://` on a library, so `workspace://current/control` is a library address;
- `{?wait}` on the `control` part: `workspace://current/control{?wait}`, a query the item
  declares, so Decided 19's miss lets it through (quick-mcp #192).

[design]: https://github.com/kubed-io/quick-mcp/wiki/2026-12-08-resource-libraries-design
