# Session touch-ups: the cascade's edges, and what the live test found

> **History.** Shipped in #92 and amends the capabilities design. What it asked for now lives in
> the living spec: [session-settings](../specs/session-settings.md) (SET-2 to SET-48). The rulings
> hold as follows: only what a caller passed is remembered, config and client read afresh in SET-8
> and SET-10 (ruling 1); a version stays with its browser in SET-12 (ruling 2); a remembered owned
> key on an explicit open in SET-34 (ruling 3); who a version's refusal blames in SET-39 and SET-40
> (ruling 4); the Grid listing's `grid_listed` in SET-47 (ruling 5); an untrusted certificate in
> SET-41 (ruling 6); a passed version pinning its browser in SET-11 (ruling 12); `resize` as the
> caller's in SET-15 (ruling 13); a record with no sources in SET-20 (ruling 14); each setting's
> source in SET-8 and SET-47 (rulings 11, 15). Rulings 7 to 10 and the pills in 15 are the
> admin UI's, and are in admin-ui.
> **Overtaken:**
> - `X-Version` in ruling 4: the header is `Sf-Version` (SET-3).

**Status: SETTLED 2026-10-27, issue #92.** Every ruling below was settled on
the issue's thread, and nothing is open. This spec follows
`2026-10-26-session-capabilities-design.md` (#82 / PR #87) and amends that
spec's rulings 11, 16 and 20 and its cascade section. Its rulings 1–31 hold
otherwise. The admin UI is drawn in project-docs, `design/session.md`, which
follows rulings 7 and 15.

Rulings marked *Dr K* are settled by him. Rulings marked *agent's call* were
told to Dr K on #92 and accepted.

## Brief

A code audit of #87 against its spec, and a live test on the cluster
(2026-10-27), found eight gaps:

- three in the settings cascade (items 1–3);
- one in how the admin reads a failed Grid listing (item 4);
- one bare Selenium error (item 5);
- three in the Session tab (items 6–8).

Each one was confirmed, either by a probe through the real `Workspaces` /
`Actions` or live. None is covered by a test today. Each fix gets a test
through the real entry point: `open_session`, `POST /browser` or the admin
payload (Dr K).

## Rulings

1. **A workspace remembers only what a caller passed** (Dr K, 10-27). This
   applies to every setting: `browser`, `version`, `width`, `height`,
   `page_load_timeout`, `script_timeout`, and, as before, `insecure` and
   `capabilities`.
   - Config (`session.*`) and the client's defaults (`?param` / `X-…`) are
     read fresh at every explicit `open_session`.
   - A reopen after a reap replays the whole stored set, as today, so a
     browser never changes shape mid-task.
   - This is #82's ruling 7 (store the inputs, recompute the output; config
     changes take effect at the next open) applied to the named options.
     Today `open_browser` stores the cascade's whole result. Config and
     client values are frozen into it as "this workspace's last values", so a
     changed `SESSION_VERSION`, `SESSION_BROWSER` or window never reaches a
     workspace that has already opened.
2. **A version stays with its browser: #82 ruling 20, generalised**
   (agent's call). The rule walks the layers in order: config < client <
   workspace < call.
   - When a layer names a browser different from the one in effect, every
     version from the layers below it is dropped.
   - A version given in that same layer stands.
   - The same browser keeps the version.

   Today only a remembered version is dropped. So with `SESSION_VERSION=152`,
   `open_session(browser="firefox")` asks for Firefox 152 and waits out the
   Grid's 300 s.
3. **A remembered owned key on an explicit open gets #82 ruling 26's way
   out** (agent's call). When the call did not pass `capabilities`, the
   inherited object is checked as remembered. The 400 then adds: clear it
   with `open_session(capabilities={})`. Today only the reap path says so. An
   explicit `open_session()` fails with "browserName cannot be sent in
   capabilities: use browser= instead", for a key the caller never sent.
4. **A node refusal blames the version only when it is the caller's: #82
   ruling 16, amended** (agent's call).
   - A version from config alone is the operator's, like config
     capabilities. A refusal that sent no raw keys is then a 503.
   - A version from `X-Version` / `?version=`, from the call, or remembered
     from a call is the caller's, and the refusal is a 400. A header is part
     of the request, so the identical request fails again.
   - The 400 names where the version came from, for example
     `version 152, from X-Version`.
5. **The admin payload says whether the Grid listing answered** (agent's
   call). When it did not, a row that still names a browser is not called
   reaped, and nothing else on it reads as idle. Today a failed `/status`
   makes `live` false on every row, and ENDED reads "reaped after 300 s idle"
   for browsers that are running.
6. **`InsecureCertificateException` is a 400 that says what to do** (agent's
   call).
   - It comes from `open_session(url=…)` and `navigate` alike. Today it is
     unmapped, so it is a 500 with Selenium's text.
   - The message points at `open_session(insecure=true)` for a site with a
     self-signed certificate, and says an insecure browser gets no saved
     site data. For example: *the site's certificate is not trusted: for a
     site with a self-signed certificate, open_session(insecure=true); an
     insecure browser gets no saved site data.*
   - A failed open still quits its browser (AGENTS.md), and the message is
     how the caller gets one back.
   - Firefox now refuses bad certificates like Chrome does (#82 ruling 23),
     so more callers will hit this.
7. **An INSECURE row** (Dr K). The WORKSPACE card shows `INSECURE on` only
   when it is on, like RECORD. It shows on an idle card too, because
   `insecure` is carried over. This was a gap in the design, not in the build.
8. **CAPTURE reads `off`** (Dr K). The UI copy rules allow no helper text.
   Today it reads `off · open_session(capture=true) turns it on`.
9. **WINDOW reads `1400×1000`** (Dr K). This applies in the admin card and in
   the MCP app's context pill, which shows the same raw string. It is display
   only: the stored and served `WxH` string does not change.
10. **The Capabilities fold is remembered per workspace** (agent's call).
    Today it is remembered by section id alone, so opening it on one
    workspace opens it on all of them.
11. **Each stored setting records its source** (agent's call): `config`,
    `client` or `caller`. The source is kept on the record beside `settings`;
    the field's name is the plan's.
    - An explicit open inherits only the `caller` settings.
    - A reap replays every setting.
    - After a reap, the version's stored source still decides ruling 4. A
      bare list of the caller's keys could not tell config from client.
    - `record` and `capture` keep their own rule: never inherited, replayed
      after a reap.
12. **A version passed pins its browser** (agent's call). When a call passes
    `version` (other than `latest`) and no `browser`, the browser in effect
    at that open is stored as the caller's too. Otherwise a remembered `152`
    would follow a later `SESSION_BROWSER` change onto the other browser,
    which is item 1's bug coming back through ruling 1. `version="latest"`
    pins nothing.
13. **`resize` is the caller's** (agent's call). It marks `width` and
    `height` as `caller`, so a resized window is carried over, as it is today.
14. **No compat path for old records** (Dr K, 10-27). selenium-flow has one
    user, so there is no backward compatibility until a second one.
    - A record stored without sources is not read as all-caller.
    - It loses its settings, and it lets go of its browser. The browser is
      not quit: the Grid reaps it as it would any idle one. The next call is
      told to call `open_session`, which starts from config, the client and
      its arguments.
    - Its history, its saved site data, what its last open sent and ran,
      and its files on disk stay.
    - The browser goes because of what its missing settings would cause. A
      reap would reopen it as the config's default browser, and a Firefox
      would be reported as Chrome on the bus.
    - The changelog says both halves.
15. **Each WORKSPACE row shows its value and a source pill** (Dr K, 10-27;
    amends #82 ruling 11).
    - Every row keeps the value the last open used.
    - The pills are the Capabilities rows' pills: `config` in a blue
      outline, `client`, and a solid pill for the caller's own. `client` is
      new.
    - A pill other than the caller's means the next open reads that setting
      fresh.
    - This is the same idle and live. Today's config value is not computed:
      the admin cannot see a client's headers anyway.

## Design

### The cascade

`resolve` in `workspace/settings.py` returns the merged settings **and** each
one's source. Its layers are:

- **config**: `from_settings`;
- **client**: `caller.defaults`;
- **workspace**: the record's `caller` settings;
- **call**: the explicit arguments.

A value from the workspace or the call layer has the source `caller`. Ruling
2's browser and version walk happens inside `resolve`, layer by layer, and
replaces the pre-pop in `open_browser`. The strict check on an explicit
`browser` and every coercion stay as they are.

`open_browser` in `workspace/workspaces.py`:

- inherits the record's `caller` settings only, still without `record` and
  `capture`;
- checks the inherited raw object as remembered when the call did not pass
  `capabilities` (ruling 3), still before the held browser is ended;
- stores the resolved settings and their sources through `remember`. A
  passed version adds `browser` to the caller's set (ruling 12).

The reap path (`Workspaces.resolved`) replays `record.settings` whole, as
today, and passes the version's stored source on. `Workspace.reshaped`, used
by `resize`, marks the window as the caller's (ruling 13).

`Workspace` in `workspace/store.py` gains the sources field. `from_json`
applies ruling 14 and stays pure: a record with no sources, or malformed ones,
reads with no settings, no sources and no session id. The next write persists
the cleaned record. An owed recording note is on disk, so it is filed when the
Grid ends the session, as for any browser.

### The version's source on the open

`Actions.open_session` takes whether the version is the caller's, or its
source, as a keyword, and hands it to `session_caps.build`. `Built` carries
it, and `not_created` blames the version only when it is the caller's, naming
the source in the 400.

The reap replays settings into `Actions.open_session` as keywords, so the
source must not be a stored setting that `SETTINGS` lists. It travels beside
the replay. How is the plan's call.

The 503 for a refusal the caller is not blamed for may name a config version
as a possible cause for the operator. That is the plan's call too.

### Errors

`errors.py` is the one place a failure gets its status:

- `InsecureCertificateException` joins the 400s.
- Its sentence (ruling 6) is said where `Unresolved` is: in `browser.go` or
  in `faults`, the plan's choice. It must cover `navigate` and the first page
  of an open.
- The 400 descriptions in `spec/` name the certificate case, since a status's
  causes go with its `responses` block.
- `references/TROUBLESHOOTING.md` gains a short entry.

### The admin payload and the Session tab

The per-workspace payload in `http/admin/workspaces.py` gains:

- whether the Grid listing answered (ruling 5). It goes at the top level
  beside `live_enabled`, or on each row; the plan's call;
- `insecure` (ruling 7);
- each setting's source (ruling 15).

`ui/src/lib/types.ts` follows.

`ui/src/admin/SessionPane.svelte`:

- **The WORKSPACE rows carry source pills** (ruling 15).
- **INSECURE** shows when on (ruling 7).
- **CAPTURE** reads `off` (ruling 8, `captureFact` in `ui/src/lib/format.ts`).
- **WINDOW** uses `×`, through one helper shared with
  `ui/src/lib/views/ContextView.svelte` (ruling 9).
- **A row whose listing failed** is not read as reaped or idle by ENDED, IDLE
  TIMEOUT or anything else that reads `row.live` (ruling 5). Its wording is as
  few words as the copy rules allow.

The fold is keyed per workspace (ruling 10). One way is a fold key on
`Section` that defaults to its id, which keeps the DOM id stable for the tests
and the styles.

### What a model is told

- `open_session`'s docstring is prompt. "Both remembered" and "All
  remembered" become: remembered when you pass it; otherwise the server's
  and your connection's defaults apply at each open. Keep it short.
- `references/WORKSPACES.md` (*Choosing the browser*) and `settings.py`'s
  module docstring say the same.
- `workspace://current` still shows the stored settings. Adding their sources
  there is the plan's call.
- AGENTS.md's cascade lines ("this workspace's last values") are corrected in
  the same change.

## Out of scope

- Ending a failed open's browser any differently.
- Any new named option.
- Headless (#86).
- The live view (#83).

## Tests and checks

**Unit tests:**

- **Ruling 1:**
  - a changed config `browser`, `width` or `version` reaches the next
    explicit open;
  - a client header dropped between opens no longer applies;
  - a reap replays the old set unchanged.
- **Ruling 2:**
  - a config version is dropped by an explicit other browser;
  - a client version is dropped by an `X-Browser` other than config's;
  - the same browser keeps the version;
  - a version in the same call stands.
- **Ruling 3:** a remembered owned key on `open_session()` is a 400 with the
  `capabilities={}` way out, and the held browser is not ended.
- **Ruling 4:**
  - a config-only version refused: 503;
  - an `X-Version` refused: 400, naming `X-Version`;
  - an explicit or remembered version: 400;
  - after a reap, the stored source still decides.
- **Ruling 5:** the admin payload with the Grid listing failing, and
  `SessionPane.test.ts` not saying reaped.
- **Ruling 6:** `InsecureCertificateException` is a 400 with its sentence,
  through `open_session(url=…)` and through `navigate`.
- **Rulings 7–10 and 15:**
  - `SessionPane.test.ts`: pills by source, INSECURE;
  - `format.test.ts`;
  - a fold test across two workspaces.
- **Rulings 11–14:**
  - `from_json` on a record without sources: its settings and browser gone,
    its history and site data kept;
  - `from_json` on a malformed record and on a new one;
  - `resize` marks the window as the caller's;
  - a version without a browser pins the browser.

**These must pass unchanged in intent:**

- `tests/test_surfaces.py`;
- `test_request_schemas_are_the_tool_schemas`;
- `tests/test_wiki.py`, once the pages are regenerated with
  `scripts/generate_wiki.py`.

**No new integration flow** (AGENTS.md: less is more).

**The checks:**

- `ruff check .` and `pytest`;
- `npm --prefix ui ci && npm --prefix ui run build`, then `test`, `check` and
  `lint`.

**The CHANGELOG lines**, terse:

- `Fixed:` an explicit `open_session()` picks up changed server and
  connection defaults, and carries over only what you passed.
- On upgrading, workspaces forget their remembered settings and the browser
  they held, once; their history, saved site data and files stay.
- `Fixed:` an untrusted certificate is a 400 that says to use
  `insecure=true`.
- The Session tab's WORKSPACE card shows where each setting came from, and
  INSECURE.

## Open

Nothing is open.

## Where the code is (checked on `issue-92`, 2026-10-27)

The plan, `docs/superpowers/plans/2026-10-27-session-touch-ups.md`, makes
the calls this spec leaves to it.

**`workspace/`**

- `settings.py`:
  - `SETTINGS` (126);
  - `FROM_CONFIG` (152);
  - `from_client` (171);
  - `resolve` (192).
- `workspaces.py`:
  - `describe` (345);
  - `resolved`, the reap replay (495–576), with its remembered check (530);
  - `open_browser` (979), with the version pre-pop (1014–1021), the raw check
    (1034) and `remember` (1067);
  - `remember` (1137);
  - `reshape`, the resize write (1257).
- `store.py`:
  - `Workspace` (98);
  - `window` (164);
  - `from_json` (181);
  - `reshaped` (247).

**`core/`**

- `actions.py`: `open_session` (273), which builds and maps a refusal (329–347).
- `session_caps.py`:
  - `check` (163);
  - `build` (250);
  - `Built.version` (155);
  - `not_created` (389).
- `browser.py`: `go`, where `Unresolved` is raised (744–760).

**Elsewhere**

- `errors.py`: `CALLER` (73), `status_for` (129).
- `spec/builder.py`: `RESOURCE_400` (97) and the actions' 400 (225).
- `http/admin/workspaces.py`: the Grid listing (403–409) and the row
  (502–570).
- `mcp/tools.py`: `open_session`'s docstring (393–429).
- In `ui/src/`:
  - `admin/SessionPane.svelte`;
  - `admin/Section.svelte` (`folds`);
  - `lib/format.ts` (`captureFact`, 150);
  - `lib/views/ContextView.svelte` (27);
  - the source pill styles, global in `app.css` (160–163) since #87.
