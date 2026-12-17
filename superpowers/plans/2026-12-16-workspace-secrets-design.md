# Workspace-Scoped Secrets Design

> **History.** Drafted 2026-12-16 for #292 (PR #298), sub-issue 3 of the epic #289 (workspaces
> own their state). The brief is #292's draft spec, which the epic approved on 2026-12-16 with the
> parent's rulings folded in: global wins a clash, a catalogue always exists, the no-merge rule,
> #290's interface as merged, the two hardenings, and the global token hook for #294. Dr K
> approved the spec on PR #298 the same day. No draft spec was on the branch, so this is the first,
> finished from the issue's notes and checked against the code; "Corrections found at plan time"
> lists where it differs from them. The plan beside it is
> [workspace secrets](2026-12-16-workspace-secrets.md). Nothing has shipped yet. When it ships,
> SEC-75 to SEC-78 hold it, beside SEC-8, SEC-13, SEC-14, SEC-16, SEC-26, SEC-33 and SEC-74, which
> it rewrites, and WS-61, WS-65 and WS-66.
>
> **Shipped (2026-12-17, PR #298).** `Catalogue.view(workspace)` and `View`, one snapshot per
> scrub, bind or listing, with the clash check and the workspace parts; `SecretKind.scope`,
> `SCOPES`, the required `BUILT_IN` kinds, `WorkspaceSource`, `WorkspaceOwner` and the `workspace`
> kind (`WorkspaceMappings`); `secrets.entries` in `workspace.yaml`, its WS-66 row,
> `Configs.guard` and `Configs.kept_names`; a catalogue that always exists, with `active` and `off`;
> `scope` and `workspace` on listing entries, `Catalogue.listing_all` and `GET
> /admin/workspaces/{key}/secrets`; the global token hook. It differed from the plan as follows.
> An unknown field in a secret's entry is refused with its own sentence (`is not a field of a
> workspace secret`), and a `file`, `env` or `masked` of the wrong type, or a key that is not a
> mapping, gets the "is exactly one of" sentence. `secrets.entries: {}` reads as the default row.
> A workspace part's revision also hashes where each usable key is read from, so a key moved to
> another file or variable moves it. The goldens could not be committed on their own, because the
> job makes one commit per run: `openapi.json` moved in Task 2's and Task 5's commits,
> `admin-routes.json` in Task 5's. With a `data.dir` the catalogue is active even when nothing is
> mapped, so capture holds a page's events until its workspace's view is built ("Found while
> building"); the capture tests read through a bounded `settled()` wait (`tests/capture_events.py`),
> and `test_show`'s `chatty` sets `capture.heard = None`. `Catalogue.listing_all` leaves out a
> workspace whose view cannot be built, logged by name and type, and a failure of the global part
> fails the listing. The admin UI's Secrets tab (`SecretsPane`) and the MCP app's secrets view
> (`SecretsView`) key entries on scope, workspace and name, so a clash's two entries both show, and
> the tab says `No secrets are configured on this server.` for an empty list too: the plan left
> `ui/` alone. A missing built-in kind raises its `RuntimeError` whenever any kind is
> installed; with all missing, the entry-point group's own error comes first. `_refusal` picks the
> workspace sentences for any entry whose origin is a workspace's, and the parse refuses a missing
> or empty leash first. No shipped kind defines `token()` yet; #294's will. SEC-75 to SEC-78 hold
> it, with SEC-1, SEC-8, SEC-13, SEC-14, SEC-16, SEC-19, SEC-26, SEC-33, SEC-34 and SEC-74
> rewritten, WS-61, WS-65, WS-66, CAP-60, SITE-53, RUN-19 and RUN-25.
>
> **Corrected (2026-12-17, #305, PR #307).** A mapping may no longer name the server's own
> credentials: `AUTH_TOKEN`, what `secrets.temp.key` names, or the service-account token. It is
> refused on save and on load. SEC-84 holds it, with SEC-76 and WS-68 reworded.
>
> **Corrected (2026-12-18, the epic's review on PR #297).** A file under `/proc` is refused too:
> `/proc/self/environ` holds `AUTH_TOKEN` and an `{env}` temp key, so mapping it bypassed the env
> denial. The denied paths are resolved at each check, not at boot, so a key on a Kubernetes Secret
> volume stays denied after the Secret is updated. SEC-84 holds both.

## Why

Every secret today is global. An operator who wants one workspace's agent to use a credential puts
it in `secrets.dirs` or `secrets.entries`, and then every workspace sees it. The catalogue has no
notion of a workspace: `Catalogue` keeps one process-wide snapshot, and `listing(workspace)` only
echoes the name back.

The epic rules that secrets are scoped global and workspace, as flows already are, and that the
catalogue takes the workspace. The first workspace secret is a **mapping**: a
`secrets.entries`-style entry in the workspace's own `workspace.yaml` that points at a file or an
environment variable already on the server. Temp secrets (#294) are the other workspace kind and
reuse what this builds.

## Rulings this builds

Settled by the epic (Dr K):

- **Scopes.** Everything configured today (`secrets.dirs`, `secrets.entries`) is global and
  unchanged. A workspace secret is in scope only in its own workspace. "Every usable secret" means
  the global ones plus that workspace's own, never another workspace's.
- **A mapping** takes `file` and `env` keys only, never `value`. It may name any file or variable
  the server can read. It follows a global entry's rules: a leash is required, and SEC-9 to SEC-12
  stand with no `*`. Only an admin writes one, through the config routes (WS-65). It is workspace
  config, so the config keeper keeps the workspace (WS-63). With no `data.dir` there are no mappings,
  and the config routes answer 409 (WS-61).
- **No workspace ever writes a secret's value to disk.** WS-61's "no key takes a value" holds.

## The design

### 1. A name in both scopes: global wins

- A workspace secret whose name is a global secret's is refused **whole**. The global secret is
  untouched, and the rest of the workspace's config keeps working.
- The refused entry is still listed in that workspace's listings, with `scope: "workspace"` and
  `refused`: ``a global secret is named `<name>`: rename this one in the workspace's config``. It
  is logged once per process at WARNING, naming the workspace and the secret.
- `PUT /admin/workspaces/{key}/config` refuses a clash present at save time with a 400, one clause
  per clashing name: ``secrets.entries.<name>`: a global secret is named `<name>`: rename this one
  in the workspace's config``, joined by `; `. The file stays as it was.
- A global secret added later refuses the workspace entry at the next view build, as above.
- **This differs from flows on purpose.** FLOW-15 lets a workspace flow shadow a `global` one of the
  same name. Shadowing a secret would stop the scrub from masking the global value in that
  workspace, and would make `[secret:name/key]` mean different values in different places. Global
  wins, so the scrub stays complete and every marker means one secret.
- The same rule covers #294's temp secrets.

### 2. A catalogue always exists; "off" is decided per view

- `from_settings` never returns `None`. When no kind built anything, it logs at INFO and returns an
  empty `Catalogue`.
- `Catalogue.active` says whether any kind built anything, global or workspace. A server with no
  `secrets.dirs`, no `secrets.entries` and no `data.dir` is inactive. It behaves exactly as SEC-8
  says today: nothing is read or scanned, and there is no thread hop.
- A view (section 4) has two properties for "nothing here":
  - **`empty`:** it holds no usable secret. A scrub with an empty view reads no forms, builds
    nothing and scans nothing. It returns the result as the same object, unless the browser still
    holds forms from before: those keep masking until the browser ends (SEC-34).
  - **`off`:** no global kind built anything, and this workspace maps nothing, refused entries
    included. The listing and a bind answer the miss for an `off` view. The sentence names both ways
    in: `secrets are not enabled for this workspace: the server has no secrets.dirs or
    secrets.entries, and this workspace's workspace.yaml maps none`.
- Every `catalogue is None` check goes. Each one becomes `catalogue.active` or `view.off`, in
  `scrub.py`, `secrets.register`, `secrets.check`, `SecretLibrary`, the admin routes and
  `server.py`'s capture wiring. `Scrubber(None)` still means off, for the tests and for a
  `Workspaces` built without a catalogue.
- `GET /admin/secrets` keeps `enabled`, which is now `catalogue.active`.

### 3. Workspace-scoped kinds (an extension of #290)

- `SecretKind` gains `scope: ClassVar[Literal["global", "workspace"]] = "global"`.
- `kinds()` reads `role` and `scope` with `getattr`. A kind with a missing or unknown `role`, or a
  missing or unknown `scope`, raises the `TypeError` it raises today for an unknown role. A
  workspace-scoped kind must be a source: a workspace overlay raises `TypeError` too, because a
  workspace kind never merges over a global secret (section 4).
- **The built-in kinds are required.** `filesystem`, `config` and `workspace` missing from
  `discover()` stops the boot with a `RuntimeError` naming the kind and the reinstall:
  `secrets.selenium_flow.kubed.io: the built-in kind 'config' is not installed; install
  kubed-selenium-flow (pip install -e . in a checkout)`. A partly stale install no longer drops
  `secrets.entries` and its leashes silently.
- A global kind's build stays `build(settings, *, config_file)`. A workspace kind's is
  `build(settings, *, config_file, configs)`, and #294 may add keywords.
- `from_settings(conf, config_file=None, configs=None)`. `server.py` passes `self.configs`, which
  it builds before the catalogue.
- A workspace kind's instances are **workspace sources**:

  ```python
  class WorkspaceSource(Protocol):
      kind: str
      def names(self, workspace: str) -> list[str]: ...
      def entry(self, workspace: str, name: str) -> dict | None: ...
      def value(self, workspace: str, name: str, key: str) -> str | None: ...
      def stamp(self, workspace: str, name: str) -> tuple: ...
      def token(self, workspace: str) -> Hashable: ...
  ```

  `token(ws)` is cheap and moves whenever the workspace's secrets may have changed. The catalogue
  owns a workspace source's key through `WorkspaceOwner(source, workspace)`, which has the
  `value(name, key)` and `stamp(name)` every owner has, so `_stamps` and `value` treat it like any
  other owner.
- **The mapping kind** is `WorkspaceMappings`: `kind = "workspace"`, `role = "source"`,
  `scope = "workspace"`, registered in `pyproject.toml` as
  `workspace = "kubed.selenium_flow.secrets:WorkspaceMappings"`.
  - Its build returns `[cls(configs)]` when `configs` is given and enabled (a `data.dir`), else
    `[]`.
  - `token(ws)` is `configs.load(ws).revision`: one `stat` when warm (WS-62).
  - `names` and `entry` come from `ConfigEntries.apply` run over an empty catalogue, with the
    origin's `source` set to `"workspace"` and its `location` set to `<ws>/workspace.yaml`. Merged
    over nothing, it builds whole secrets, with the same `key_sources`, `keys_unresolved` and
    `masked` handling `secrets.entries` has.
  - `value(ws, name, key)` reads the key's `file` or `env` now, through `ConfigEntries.value`.
    `stamp(ws, name)` stamps each `file` key as SEC-33 says.
  - A refused `workspace.yaml` (WS-68) maps nothing, and so does a workspace name that cannot be a
    folder. Neither raises.
  - It may read any file or variable the server can read. The spec says so plainly: an admin who
    can write a workspace's config can point a secret at anything the server's process can open.

### 4. A view per workspace, holding one snapshot

- `catalogue.view(workspace)` builds a `View` and **takes its snapshot once, when it is built**:
  1. the global snapshot, through the 30-second cache and the tokens (section 5a);
  2. each workspace source's entries for this workspace, through the workspace cache (section 5);
  3. **the clash check**, before anything is combined;
  4. the union: the global entries untouched, plus the workspace's unclashed entries.
- A workspace source never edits a global entry, never adds keys to one, never replaces its leash
  and never marks one `masked`. Among workspace sources the first match wins, in `kinds()` order.
  No path reads another workspace's entries, and `view("")` holds the global secrets alone.
- Every entry carries `scope`, `"global"` or `"workspace"`. A workspace entry also carries
  `workspace`, its workspace's name, so the admin's cross-workspace listing can say whose it is.
- The view's methods use the held snapshot: `listing()`, `own()`, `shared()`, `entry(name)`,
  `value(name, key)`, `unresolved(name, key)`, `allows(name, url)`, `revision()`,
  `forms_for(origin)` and `leashed()`, with the `empty` and `off` properties. A value is still read
  live from its owner (SEC-21). The snapshot fixes which secret and which owner, not what is in the
  file.
- **One view per call.** Each of these builds one view and uses it throughout:
  - a scrub: `_run`, `_forms`, `resource`, `carries` and `every`;
  - a bind: `check`, then `bind`, inside `binding.bind_into`;
  - a listing.

  The scrubber's `workspace` argument is a session key, so it asks for
  `catalogue.view(sessions.split(key)[0])`. `every(workspace, done)` takes the workspace.
  `_leashing`, the shared every-usable-secret read in flight, is kept per workspace. It runs the
  `leashed` of the view of the call that started it.
- **The catalogue's own methods stay**, as the global view (`view("")`): `entry`, `value`,
  `unresolved`, `allows`, `revision`, `forms_for` and `leashed`. `listing(workspace="")` lists
  `view(workspace)`. About 90 tests and the shared doubles use them. No production path outside
  `secrets.py` calls them: production code asks for a view.

### 5. Cache and revision: the workspace part

- Each workspace source's part is cached per (source, workspace), keyed by its `token(ws)`, so a
  save is seen at the next call. The cache holds 1024 parts and is guarded by a lock.
- A part is also rebuilt after `CACHE_SECONDS` (30 s), so its `file` keys are stamped again
  (SEC-33).
- A part's revision is a hash of its usable entries' stamps and leashes, as the global one is. A
  view's revision is `hash((global revision, workspace revision))`. So a rotated mapped file, or a
  saved leash, moves the view's revision, and SEC-34's rebuild follows. A save that changes nothing
  about the secrets moves nothing.

### 5a. Cache and revision: the global part, with tokens

- A global kind's instances may expose `token()`. On each view build, the global snapshot calls
  `token()` once on every global instance that has one, and compares the tuple with the cached
  one. If any token moved, the snapshot is rebuilt at once, without waiting for the 30 seconds.
  Otherwise the 30-second cache applies as it does today.
- Kinds with no `token` (`filesystem`, `config`) keep today's cache and revision exactly: with no
  token kind installed, the global revision is today's `hash((stamps, leashes))`. With one, it is
  `hash((stamps, leashes, tokens))`. So an added, deleted, moved or expired global temp secret
  moves every view's revision on every replica at its next call.
- **Cost:** one `token()` call per global instance per view build, never one per key or per
  string.
- **Failure:** a `token()` that raises fails the view build. A scrub then fails closed
  (`ScrubFailed`, SEC-41). A bind fails before anything is typed, with the error the token raised,
  logged by type. A listing answers its error. Nothing silently serves the old snapshot. #294 should
  say in its docs that a Redis outage fails scrubs while the temp kind is on redis.
- `Catalogue._cache` keeps its name and meaning, the global snapshot, where `None` means "rebuild":
  two tests set it.

### 6. The `secrets` key in `workspace.yaml`

```yaml
secrets:
  entries:
    app:
      description: The app's admin          # optional
      allowed_urls: [https://app.example.com]
      keys:
        password: {file: /mnt/app/password}
        token: {env: APP_TOKEN, masked: false}
```

- **The model**, in `workspace/config.py`: `WorkspaceConfig` gains
  `secrets: WorkspaceSecrets | None`. `WorkspaceSecrets` holds `entries: dict[str,
  WorkspaceSecret] | None`. A `WorkspaceSecret` is `description: str | None`, `allowed_urls:
  list[str]` (required) and `keys: dict[str, FromFile | FromEnv]`. Both are `_Strict`
  (`extra="forbid"`, `hide_input_in_errors`).
- **Reused from the `config` kind:** `FromFile` and `FromEnv` from `config.py`, and two rules
  factored out of `SecretEntry`'s validators as module functions: `config.bare_origins(urls)` and
  `config.key_names(keys)`. `SecretEntry` calls the same functions, so its behaviour is unchanged.
  Names follow `valid_name`.
- **Refused**, each naming the entry and key, never a value:
  - a key with `value`: ``key `password` takes `file` or `env`: a workspace never holds a
    secret's value``;
  - a key with no `file` or `env`, such as a lone `{masked}`: ``key `password` names no `file`
    or `env`: a workspace secret has no directory to provide one``;
  - a key with both, or with any other field: ``key `password` is exactly one of `{file: <path>}`
    and `{env: <NAME>}`, with an optional `masked` ``;
  - no `allowed_urls` (pydantic's `Field required`), or an empty one: ``names no site: list one
    origin per item, such as `https://app.example.com` ``;
  - a line that is not a bare origin: SEC-11's sentence, which shows the rebuilt origin only;
  - no keys: ``names no key: add at least one under `keys` ``.

  The key checks run in a `mode="before"` validator, so each bad key is one clause of the WS-68
  reason, not a pydantic union's list of failures. A bad entry makes the file invalid (WS-68).
- `SETTINGS` becomes `("flows.global", "secrets.entries")`.
- **The WS-66 row**, which `rows` builds explicitly:

  ```json
  "secrets.entries": {
    "value": {
      "app": {
        "description": "The app's admin",
        "allowed_urls": ["https://app.example.com"],
        "keys": {
          "password": {"from": "file", "path": "/mnt/app/password"},
          "token": {"from": "env", "name": "APP_TOKEN", "masked": false}
        }
      }
    },
    "source": "workspace"
  }
  ```

  - `description` is present only when set, and `masked: false` only when set. Entries and keys
    keep the file's order.
  - The row is `{"value": null, "source": "default"}` when the file has no `secrets.entries`.
  - It never holds a value. A clash is not shown here: it is the listing's `refused`.
- **The save-time guard.** `Configs.guard: Callable[[str, WorkspaceConfig], None]`, a no-op by
  default, runs in `save` after validation and before the write. `server.py` sets it to
  `catalogue.refuse_clash`. So `workspace/` imports nothing from `secrets`.
- **`Configs.kept_names()`** lists the workspaces whose folder holds a `workspace.yaml`, valid or
  not, `global` excepted. It is `[]` with no `data.dir`.

### 7. Listings and refusals

- `GET /secrets` and `secret://secrets` answer the caller's view: `count`, `workspace` and
  `secrets`, sorted by name and then scope, global first. A clashing workspace entry is listed
  after the global one of its name.
- A mapping's `origins` is `[{source: "workspace", location: "<ws>/workspace.yaml"}]`.
- `GET /admin/secrets` lists every secret on the server: `{enabled, count, secrets}`, where
  `secrets` is the global entries by name, then each kept workspace's own entries, by workspace and
  name, each with `scope` and `workspace`. It reads `Catalogue.listing_all(configs.kept_names())`.
  It is not scrubbed (SEC-59).
- New: `GET /admin/workspaces/{key}/secrets` (`admin_workspace_secrets`), behind the Admin door:
  `{enabled, count, workspace, secrets}`, the workspace's own entries first (clashes included),
  then the global ones, each group by name. A key that can own no library is the 400 the config
  routes give (`library(key)`). It answers with no `data.dir` too, listing the global ones.
- The admin history's secret rows (`http/admin/site_data.py`) read the view of the workspace whose
  history they show.
- `_refusal` picks its sentence by the entry's source:
  - a directory gets today's directory sentences;
  - `secrets.entries` gets today's config sentences;
  - a workspace secret gets `_WORKSPACE_UNLEASHED`: ``add `allowed_urls` to
    `secrets.entries.<name>` in <ws>/workspace.yaml, one origin per item (such as
    `https://app.example.com`).``, or `_WORKSPACE_UNPARSED`: ``fix
    `secrets.entries.<name>.allowed_urls` in <ws>/workspace.yaml, which names no usable site.``
    This is a backstop, since the parse refuses both first. It is there for a later workspace kind.
- `spec/schemas.py`'s `SecretEntry` gains `scope` (`"global"` or `"workspace"`) and `workspace`.
  The `/secrets` 400 description names both ways in.

### 8. Boot line

`main._secrets_summary` returns `off` when the catalogue is inactive. Otherwise it gives today's
counts, with `, mapped per workspace` added when the workspace kind built: `secrets=0 dirs, 0 from
config, mapped per workspace`.

## Spec edits

- `secrets-and-scope.md`:
  - SEC-1: names the workspace mapping's home in WS-61.
  - SEC-8: rewritten for section 2.
  - SEC-13 and SEC-14: `scope`, `workspace`, the workspace refusal sentences.
  - SEC-16: the view, and the new miss sentence.
  - SEC-26 gains the definition: a workspace's usable secrets are the global ones plus its own.
    "Every usable secret" in SEC-32, SEC-36 to SEC-40, SEC-55, SEC-56, SEC-61, SEC-62 and SEC-67
    then means the workspace's.
  - SEC-33 and SEC-34: the view's revision, the workspace part, tokens.
  - SEC-74: `scope`, the `workspace` kind, `token()`, the required built-ins, the `TypeError`s.
  - New: SEC-75 (scopes and the view), SEC-76 (the mapping), SEC-77 (global wins, and why it
    differs from FLOW-15), SEC-78 (the admin listings).
- `workspaces-and-sessions.md`: WS-61 (`secrets` is the second key), WS-65 (the 400 for a clash),
  WS-66 (the `secrets.entries` row).
- `capture.md`: CAP-60's "with secrets configured" becomes "while secrets are on (SEC-8)".
- `config.md`: nothing. Its rows describe the server's config, which does not change.
- The wiki: `Secrets.md` gains a section on a workspace's own secrets. The skill's
  `signing-in/references/SECRETS.md` stops saying every secret is shared. `list_secrets.md` is
  regenerated.
- A changelog line: this is operator-visible.

## Corrections found at plan time

These came from reading the code against #292's notes.

- **`kept_names()` does not exist.** The notes named it. The plan adds `Configs.kept_names()` over
  `WorkspaceLayout.workspaces()`.
- **"No thread hop" holds only for an inactive catalogue.** Knowing whether a workspace's view is
  empty means building it: a `stat` of `workspace.yaml`, and a token read once #294 lands. So with a
  `data.dir`, a scrub builds its view on the scrubber's threads, bounded by `BUILD_TIMEOUT`, and
  an empty view then returns the result unscanned. A server with nothing configured anywhere keeps
  today's path exactly: no hop.
- **The empty fast path keeps what the browser holds.** Returning nothing for an empty view would
  unmask forms a browser kept from a mapping since removed. SEC-34 says kept forms mask until the
  browser ends. The fast path returns the forms the workspace holds: none, in the common case.
- **`off` is a third property, beside `empty`.** The listing must still show refused entries, so
  "no usable secret" cannot be the listing's miss. `off` is "nothing configured globally and
  nothing mapped here".
- **The catalogue keeps its methods, as the global view**, because about 90 tests and the doubles
  use them. A step of the plan checks that no production module outside `secrets.py` calls them.
- **`check`/`bind` are unchanged in shape.** They are duck-typed and take a view. `bind_into` and
  `engine.resolve_step` gain a keyword `workspace`. The engine passes `call.library`, which is the
  caller's workspace for every run (`run_for` sets it from `caller.name`), and `perform_write`
  passes `sessions.split(key)[0]`.
- **The mapping reuses `ConfigEntries`**, run over an empty catalogue with the origin's source
  `"workspace"`, through a new keyword `ConfigEntries(..., source="config")`. It builds the
  entries, `key_sources`, `keys_unresolved` and the reads exactly as `secrets.entries` does, merged
  over nothing.
- **A workspace overlay is refused at boot.** The no-merge rule is enforced in `kinds()`, not only
  stated.
- **Entries carry `workspace` as well as `scope`.** The admin's cross-workspace listing needs to
  say whose a secret is without parsing `origins`. For #293.
- **The save-time clash check is a hook on `Configs`** (`guard`), set by the server, because
  `Configs` is built before the catalogue and `workspace/` never imports `secrets`.
- **Goldens:** `openapi.json` moves (`SecretEntry`'s two fields and the 400 text), and
  `admin-routes.json` gains the new route. Both are regenerated and committed on their own. The
  wiki's `list_secrets.md` is regenerated too.

## Found while building

- **The capture hold.** With a `data.dir` the catalogue is active even when nothing is mapped,
  because the `workspace` kind is built. So capture holds a page's events until that workspace's
  view build lands: one `lstat` of `workspace.yaml` on a scrubber thread, plus the global part when
  its 30 seconds have passed. A read in the same instant can miss the newest rows by a few
  milliseconds. A page firing more than `PENDING_EVENTS` events in that window drops the oldest,
  counted in `dropped`. Dr K has not ruled; the default is to accept it and document it, in SEC-8
  and CAP-60.

## Left to siblings

- **#294 (temp secrets):** the `temp` and `temp-workspace` kinds through this interface: a global
  source with `token()`, and a workspace source with `token(ws)`; the clash rule for an add and
  for a move to global; the boot line's count of its kind; the docs line on a Redis outage.
- **#293 (admin UI):** draws `GET /admin/secrets` with `scope` and `workspace`, `GET
  /admin/workspaces/{key}/secrets`, and the WS-66 `secrets.entries` row (UI-51, UI-72).
