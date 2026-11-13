# Flows know where they apply: sites × paths, hinted when the page changes: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A flow can declare the `sites` and `paths` it applies to. A result that leaves the browser on one of them names the flow in `flows_here`, and so do `open_session`, a run's report, `workspace://current` and `GET /browser`.

**Architecture:** A pure matcher, `flows/places.py`, parses and checks the two lists and answers `applies(url)`. `urls.page_key` is what matching reads from a URL. The flow store keeps each library's placed flows in a cache keyed on `revision()` and answers `flows_here(workspace, url)`. `Workspaces` is handed that function as `hints=` by `server.py`. It decides when to hint in `touch`, inside the store's `fn`, by comparing page keys, and calls `hints` outside `fn`, in `settle`, `open_browser`, `_held` and `describe`. The published shapes gain one optional field.

**Tech Stack:** Python 3.11+, `urllib.parse`, `cachetools`, FastMCP 4, Starlette, pytest. No UI change.

**Spec:** `docs/superpowers/specs/2026-11-12-flow-sites-paths-design.md`, settled and approved on 11-12 (rulings 1-27). This plan does not edit it. Where the code differs from what the spec says about it, *Design* says so and the plan follows the code.

## Design

The spec is the design. This plan settles the following where the spec left the call open, or where the code differs from what the spec says about it.

### Where the plan departs from the spec's text, and why

- **`store.version()` is `FlowStore.revision()`** (`flows/store.py:319`). It is the same token, built from each file's name, inode, size and mtime. Ruling 5 keys on it.
- **`page_key` lives in `urls.py`, not `flows/places.py`.** `touch` is in `workspace/`, which must not import `flows/`, and it needs `page_key` inside the store's `fn` (ruling 18). AGENTS.md: "Shared pure rules live in their own small modules — `names.py`, `urls.py`…". `places.py` reads URLs through it, so there is still one reading for matching. It is a fourth reading and none of the three that ruling 2 rules out. The separation test against `secrets` (ruling 8) is unchanged.
- **`save_flow` is in `flows/api.py`** (`:459`), not `mcp/tools.py`. Its arguments are described with `Annotated[…, Field(description=…)]`, as `mcp/tools.py` does.
- **The cache is per library, not per workspace.** Ruling 24 has "cached per workspace under the pair of tokens". Here each library (`acme`, `global`) is cached under its own `revision()`, and `flows_here` merges the two on every call, which is cheap. A hit still costs two `revision()` stats and no read. A `global` change still misses for every workspace. A flow whose places cannot be read is then logged once per version of its library (ruling 22), not once per workspace that reads `global`. The spec's `FlowStore.catalogue` name is not used: `flows/api.catalogue` is already the listing.
- **A scheme change can hint.** Ruling 18 compares host, port and path, where the port is the URL's explicit port or its scheme's default (ruling 23). So `http://example.com/login` → `https://example.com/login` changes the port from 80 to 443 and hints. That matches the ruling's principle that a change is what matching reads: a site written `example.com:443` really does apply on one and not the other.

### `urls.page_key`

```python
def page_key(url: str | None) -> tuple[str, int, str] | None:
```

It returns `(host, port, path)`, or `None` for anything that is not an http(s) URL with a host. It **never raises**, because `touch` calls it inside the store's `fn`.
- `host` is `urlsplit(url).hostname`, lowercased and without brackets. A non-ASCII host is IDNA-encoded (`host.encode("idna").decode("ascii")`), and one that will not encode is `None`.
- `port` is `.port` or `DEFAULT_PORTS[scheme]`. A port that does not parse (`:99999`, where `.port` raises `ValueError`) is `None`.
- `path` is `.path` with trailing `/` stripped, so `""` is the root.

### `flows/places.py`

It is plain Python. It imports `urls` and nothing from `secrets`, and is listed in `test_boundaries`' `NO_SELENIUM`.

```python
SITES, PATHS = "sites", "paths"
SITES_DESCRIPTION: str   # copy below
PATHS_DESCRIPTION: str

@dataclass(frozen=True)
class Site:
    host: str            # lowercased, IDNA, no brackets; without "*." when wildcard
    port: int | None     # None: any port
    wildcard: bool       # written "*.host": any depth of subdomain, never the apex

@dataclass(frozen=True)
class Places:
    sites: tuple[Site, ...] | None          # None: any site
    paths: tuple[re.Pattern[str], ...] | None  # None: any path

    @classmethod
    def parse(cls, document) -> Places | None: ...  # None when neither is declared; ValueError when problems()
    def applies(self, url: str | None) -> bool: ...

def problems(document) -> list[str]: ...
```

- **Absent** means the key is missing or `null`. `parse` strips whitespace around each entry, because coercing is cheaper than refusing (AGENTS.md, "Coerce, don't trust"), and lowercases a site.
- **A path pattern** compiles to one anchored regex over the normalised path (trailing `/` stripped):
  - `**` as a whole segment becomes `(?:/[^/]*)*`;
  - any other segment becomes `/` and its text split on `*`, each part `re.escape`d and joined with `[^/]*`;
  - the pattern `/` compiles to `^$`;
  - the match is `fullmatch`, with case.
- **`applies`** takes `page_key(url)`, which is `False` when `None`. It then needs some site to match (`port is None or port == key.port`; the host equal, or for a wildcard ending in `"." + host`) and some path regex to `fullmatch`. An absent axis matches anything on that axis.
- **`problems`' sentences**, word for word, in the order the entries are written. `{s}` is the entry as written (`repr`), `{host}` the fix:

  | Input | Sentence |
  |---|---|
  | `sites` not a list of strings | `sites must be a list of sites, such as [localhost:8080, example.com]` |
  | `sites: []` | `sites is empty: leave it out to match any site` |
  | a scheme (`://`) | `sites: {s} has a scheme; write {host}: a site matches http and https alike` |
  | userinfo (`@`) | `sites: {s} has a user name; write {host}` |
  | a path, query or fragment (`/`, `?`, `#`) | `sites: {s} has a path; write {host}, and put the path in paths` |
  | bare `*` | `sites: '*' matches every site; leave sites out to match any site` |
  | `*` anywhere but a leading `*.` | `sites: {s} has a * that is not at the front; write *. in front only, as in *.example.com` |
  | a port not 1-65535 | `sites: {s} has port {port}; a port is a number from 1 to 65535` |
  | no host, a host that will not IDNA-encode, or a bracketed host that is not IPv6 | `sites: {s} is not a host name` |
  | `paths` not a list of strings | `paths must be a list of paths, such as [/login, /admin/login]` |
  | `paths: []` | `paths is empty: leave it out to match any path` |
  | no leading `/` | `paths: {p} must start with /` |
  | `?` or `#` | `paths: {p} has a query or fragment; write {path}: a path matches whatever query follows it` |
  | `**` inside a segment | `paths: {p} has ** inside a segment; ** stands alone between slashes, as in /docs/**` |
  | `//` | `paths: {p} has an empty segment (//)` |

  `{host}` is the entry's host, with `:port` when one was written. For a scheme or userinfo entry it is read with `urlsplit`. For a path entry it is everything before the first `/`, `?` or `#`.
- **The copy** that `save_flow`, `flow://schema` and the OpenAPI `Flow` share:
  - `SITES_DESCRIPTION`: "Where this flow applies: hosts with an optional port, such as localhost:8080, example.com or *.example.com. A site with a port matches only that port; one without matches any. The scheme is ignored. Leave it out to match any site. A flow with neither sites nor paths is never named in flows_here. This is for finding a flow, never a restriction: a run is not stopped by it."
  - `PATHS_DESCRIPTION`: "The paths this flow applies at: exact, with * for one segment and ** for any depth, such as /login or /apps/*/settings. The query and fragment are ignored. Leave it out to match any path."

### The store's hint

In `flows/store.py`:

```python
HINT_URI = "flow://flows/{name}"   # equal to flows.api.FLOW_URI; a test holds them together
HINT_CAP = 10
LIBRARIES = 256                     # libraries kept in the cache

class Placed(NamedTuple):
    name: str
    places: Places
    hint: dict   # {name, uri, description, parameters, required[, shared]}

class FlowStore:
    def flows_here(self, workspace: str, url: str) -> list[dict]: ...
    def _placed(self, library: str) -> tuple[frozenset[str], tuple[Placed, ...]]: ...
```

- **`_placed`** answers every flow name in the library, and the flows that declare places, sorted by name. It is cached in `self._hints`, an `LRUCache(maxsize=LIBRARIES)` of `library -> (revision, answer)`, under a `threading.Lock`. `FlowStore.__init__(self, root)` calls `super().__init__(root)` and makes both. `revision()` and the build run outside the lock, and only the cache read and write run inside it.
- **Building** reads each document through `_loaded`. It skips one that reads as absent.
  - `parameters` is `list(Shape(doc).properties)`, in declaration order, and `required` is `Shape(doc).required`.
  - `description` is the document's string, else `""`.
  - `shared: True` is set when `library == GLOBAL_WORKSPACE`.
  - A flow whose `Places.parse` raises is left out of the placed tuple and logged once per build: `log.warning("flow %s/%s is never hinted: its sites or paths cannot be read", library, name)`. That is never the values (ruling 22).
- **`flows_here`** takes the workspace's own placed flows that `applies(url)`. Then it takes `global`'s, except a name the workspace has at all, placed or not (ruling 13), and except when the workspace *is* `global`. It returns the first `HINT_CAP`, each `copy.deepcopy(p.hint)`, because the cache's entries are shared. A missing data directory or an empty library answers `[]`.

### `Workspaces`

- **`__init__`** gains `hints: Callable[[str, str], list[dict]] | None = None`, stored as `self.hints`. In `server.py`: `hints=self.flows.flows_here if self.flows is not None else None`.
- **`_hinted(self, name: str, url: str | None) -> list[dict]`** is the one caller of `self.hints`. It answers `[]` when `self.hints` is `None` or `url` is falsy. Anything raised is logged by type and answers `[]`: `log.warning("flows for workspace %s could not be hinted: %s", name, type(exc).__name__)`.
- **`touch` becomes `_touch`, and `touch` wraps it.** `touch(name, *urls, browser=None) -> dict | None` keeps its signature and returns `self._touch(...)[0]`, so its tests stand. `_touch(name, *urls, browser=None, since=None) -> tuple[dict | None, str | None]` returns the reopen's report and the page to hint for. In its `fn`:
  - with the record naming another browser, the note is `(None, None)`, as today;
  - otherwise `before = page_key(r.url if since is None else since)`;
  - `after` is the last of `urls` with `origin_of(url)` truthy;
  - the page to hint is `after` when `page_key(after)` is not `None` and differs from `before`, else `None`.
- **`settle`** gains `since: str | None = None` and `hint: bool = True`. After touching, when `hint` and the touch named a page, `here = self._hinted(name, page)`, and a non-empty `here` is set on `result["flows_here"]`. With `touch=False` there is no touch and no hint.
- **`open_browser`** sets `told["flows_here"]` from `_hinted(name, told.get("url"))` when non-empty, just before it returns. **`_held`** does the same from `record.url` (ruling 19).
- **`describe`** sets `status["flows_here"]` from `_hinted(name, record.url)` when non-empty, after `url` is set (ruling 25).
- **A run** (`flows/api.run_for`) reads `before = workspaces.context(workspace).get("url", "")` right after `resolved(...)`. `before_save`'s settle passes `hint=False`, and the final settle passes `since=before` (ruling 20). A flush mid-run moves the record's page, so without `since` the report would compare against the run's own pages.

### The published shapes

In `core/capabilities.py`, beside `SITE_DATA_HINT`:

```python
FLOW_HINT = {  # one entry
    "type": "object",
    "properties": {
        "name": {"type": "string", "description": "What run_flow takes."},
        "uri": {"type": "string", "description": "flow://flows/{name}: read it for the steps and the parameter schema."},
        "description": {"type": "string"},
        "parameters": {"type": "array", "items": {"type": "string"}, "description": "The parameters it declares, by name."},
        "required": {"type": "array", "items": {"type": "string"}, "description": "Those a run must be given."},
        "shared": {"type": "boolean", "description": "Present, and true, for a flow from the shared global library."},
    },
    "required": ["name", "uri", "description", "parameters", "required"],
}
FLOWS_HINT = {"type": "array", "maxItems": 10, "items": FLOW_HINT, "description": FLOWS_HINT_DESCRIPTION}
```

- `FLOWS_HINT_DESCRIPTION`: "Present only when this call left the browser on a different page (host, port or path) and saved flows say they apply there: at most 10, your workspace's own first. Run one with run_flow when its description is the task you were given and you have its required parameters; read its uri first when you are not sure. Being listed here makes a flow fit the page, not your task."
- `_page()` adds `"flows_here": FLOWS_HINT`, and so does `open_session`'s response.
- `spec/schemas.py`: `FlowRun` gains `"flows_here": FLOWS_HINT`.
- `current_workspace` gains `{**FLOWS_HINT, "description": "Present only when saved flows say they apply to url: at most 10, this workspace's own first. Read from the record, so a page that moved by itself since the last call is not reflected."}`.
- `Flow`, `FlowSummary` and `FlowSaved` gain `sites` and `paths`: `{"type": "array", "items": {"type": "string"}, "minItems": 1, "description": places.SITES_DESCRIPTION}`, and the same with `PATHS_DESCRIPTION`. `flows/api._build_document_schema` gains the same two keys.

## Global Constraints

- Python 3.11 is the floor: nothing 3.12+.
- `workspace/` imports nothing from `flows/`. `flows/places.py` imports nothing from `secrets`, and `secrets` imports nothing from it (ruling 8).
- A hint is never a reason to fail a call, and never gates a run (rulings 8, 24).
- `flows_here` is absent, never `[]`, when nothing applies (ruling 15). It is a structured field only, with no `resource_link` blocks.
- At most 10 entries, the workspace's own before `global`'s, each by name (ruling 17).
- No TTL on the cache (ruling 5). No scheduler, no loop.
- The session bus is unchanged: events stay value-free, and a hint is never an event (ruling 27).
- Not built: `flow://here`, `GET /flows?url=`, the saga's open question #14, any admin-UI change, any change to the secret leash.
- Every published shape that moves is a golden. Regenerate with `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, read the diff, and commit the goldens on their own (`CONTRIBUTING.md`).
- Wiki pages are regenerated with `python scripts/generate_wiki.py`, and `tests/test_wiki.py` passes. The wiki is the `docs/` submodule: a commit inside it, then the pointer here.
- No new integration flow (AGENTS.md: less is more).
- Never commit `openapi.yaml` or `kubed/selenium_flow/http/static/`.
- The checks, as CI runs them:
  - Python (`test.yml`): `ruff check .` and `pytest`. The integration tests need a Grid and run in CI.
  - OpenAPI (`quality.yml`): `python scripts/generate_openapi.py` succeeds.
  - Changelog (`pr.yml`): a new line under `## [Unreleased]`.
  - No `ui/` change, so no npm checks.

## Review Focus

1. **A page whose URL does not parse** (`http://example.com:99999/x`, or a page reporting junk). A person expects the call to answer as it always did, with no hint. `page_key` runs inside the store's `fn`, so a raise there would fail every call on that page. Task 1 tests that `page_key` never raises, and Task 4 tests the call.
2. **A workspace's own `login` with no places, beside `global`'s `login` that has them.** A person expects no `login` hint: `run_flow("login")` runs their own, so hinting the shared one's description would describe a flow that will not run. Task 3 tests it.
3. **An HTTP save from an n8n node sending `"sites": null`.** A person expects it to be saved as absent, as `timeout: null` is, not refused with "sites must be a list". Task 2 tests it.
4. **A site written as the person reads it, `bücher.example`.** A person expects it to match the page, which the browser reports as `xn--bcher-kva.example`. Task 1 tests it.
5. **A run with a `save_site_data` step that lands on the page it started on.** A person expects no hint, because the page did not change. The flush before the save moves the record's page, so without `since` the report would hint from the wrong page. And the flush itself never hints. Task 4 tests both.

---

### Task 1: The matcher

**Files:**
- Create: `kubed/selenium_flow/flows/places.py`
- Modify: `kubed/selenium_flow/urls.py`: `page_key`, beside `origin_of`
- Modify: `tests/test_boundaries.py`: `"flows.places"` in `NO_SELENIUM`
- Test: `tests/test_places.py` (new)

**Interfaces:**
- Consumes: `urls.DEFAULT_PORTS`, `urls.WEB_SCHEMES`.
- Produces: `urls.page_key(url) -> tuple[str, int, str] | None`. From `flows.places`: `Places`, `Site`, `problems(document) -> list[str]`, `SITES`, `PATHS`, `SITES_DESCRIPTION` and `PATHS_DESCRIPTION`, all as *Design* has them.

- [ ] **Step 1: Write the failing tests** in `tests/test_places.py`. Each case is a parametrised row of `(document, url, expected)` through `Places.parse(document).applies(url)`. Every value comes from the spec's ruling 23:

```python
SITE = {"sites": ["example.com"]}
PORTED = {"sites": ["localhost:8080"]}

@pytest.mark.parametrize("document, url, applies", [
    (SITE, "https://example.com/x", True),
    (SITE, "http://example.com:8443/x", True),          # no port written: any port
    (PORTED, "http://localhost:8080/login", True),
    (PORTED, "http://localhost:3000/login", False),
    (PORTED, "http://localhost/login", False),           # default 80
    ({"sites": ["example.com:443"]}, "https://example.com/", True),
    ({"sites": ["Example.COM"]}, "https://example.com/", True),
    ({"sites": ["*.example.com"]}, "https://a.example.com/", True),
    ({"sites": ["*.example.com"]}, "https://a.b.example.com/", True),
    ({"sites": ["*.example.com"]}, "https://example.com/", False),
    ({"sites": ["[::1]:8080"]}, "http://[::1]:8080/", True),
    ({"sites": ["bücher.example"]}, "https://xn--bcher-kva.example/", True),  # Review Focus 4
    ({"sites": ["example.com"]}, "https://user:pw@example.com/", True),
    ({"paths": ["/login"]}, "https://any.test/login", True),
    ({"paths": ["/login"]}, "https://any.test/login/", True),
    ({"paths": ["/login/"]}, "https://any.test/login", True),
    ({"paths": ["/"]}, "https://any.test", True),
    ({"paths": ["/login"]}, "https://any.test/login?next=/a#top", True),
    ({"paths": ["/login"]}, "https://any.test/Login", False),
    ({"paths": ["/apps/*/settings"]}, "https://t/apps/42/settings", True),
    ({"paths": ["/apps/*/settings"]}, "https://t/apps/4/2/settings", False),
    ({"paths": ["/report-*"]}, "https://t/report-2026", True),
    ({"paths": ["/docs/**"]}, "https://t/docs", True),
    ({"paths": ["/docs/**"]}, "https://t/docs/a/b", True),
    ({"paths": ["/docs/**"]}, "https://t/doc", False),
    ({"paths": ["/a[1]"]}, "https://t/a[1]", True),     # no glob syntax but *
    ({"sites": ["example.com"], "paths": ["/login"]}, "https://example.com/admin", False),
    ({"paths": ["/**"]}, "about:blank", False),
    ({"paths": ["/**"]}, "data:text/html,x", False),
    ({"paths": ["/**"]}, None, False),
])
def test_where_a_flow_applies(document, url, applies): ...

def test_a_flow_with_neither_declares_nothing():
    assert Places.parse({"name": "x", "steps": []}) is None
    assert Places.parse({"sites": None, "paths": None}) is None

@pytest.mark.parametrize("url", ["http://example.com:99999/", "http://[::1/", "", "not a url", None])
def test_page_key_never_raises(url):  # Review Focus 1
    assert urls.page_key(url) is None

def test_page_key_reads_host_port_and_path():
    assert urls.page_key("http://Localhost:8080/login/?q=1") == ("localhost", 8080, "/login")
    assert urls.page_key("https://example.com") == ("example.com", 443, "")
```

  Then `problems`: one row per line of *Design*'s table, asserting `problems(document) == [sentence]` with the sentence written out in full. For example:

```python
    ({"sites": ["https://example.com/login"]},
     "sites: 'https://example.com/login' has a scheme; write example.com: a site matches http and https alike"),
    ({"sites": ["example.com/login"]},
     "sites: 'example.com/login' has a path; write example.com, and put the path in paths"),
    ({"sites": ["example.com:0"]},
     "sites: 'example.com:0' has port 0; a port is a number from 1 to 65535"),
```

  Then:
  - `test_problems_are_every_one_in_order`: two bad sites and one bad path give three sentences, sites first;
  - `test_a_duplicate_is_harmless`: `problems({"sites": ["a.test", "a.test"]}) == []`;
  - `test_parse_refuses_what_problems_finds`: `pytest.raises(ValueError)` on `Places.parse({"sites": []})`.

  Kept apart (ruling 8):

```python
def test_a_flow_site_is_not_a_secret_origin():
    assert Places.parse(SITE).applies("https://example.com:8443/x")
    assert secrets.origin("https://example.com:8443/x") != secrets.origin("https://example.com/x")

def test_the_matcher_and_the_leash_share_no_code():
    for path, other in (("flows/places.py", "secrets"), ("secrets.py", "places")):
        source = (PACKAGE / path).read_text()
        imported = {n.module or "" for n in ast.walk(ast.parse(source)) if isinstance(n, ast.ImportFrom)}
        imported |= {a.name for n in ast.walk(ast.parse(source)) if isinstance(n, ast.Import) for a in n.names}
        assert not any(other in name.split(".") for name in imported), path
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_places.py -v`
Expected: FAIL, `kubed.selenium_flow.flows.places` cannot be imported.

- [ ] **Step 3: Implement** `urls.page_key` and `flows/places.py` as *Design* has them. The module docstring cites rulings 2, 8, 9, 10 and 23, and says why this is not `secrets.origin`. Add `"flows.places"` to `NO_SELENIUM`.

- [ ] **Step 4: Run the suite**

Run: `pytest tests/test_places.py tests/test_boundaries.py -v && ruff check .`
Expected: PASS.

- [ ] **Step 5: Commit** `feat: a matcher for where a flow applies, sites × paths`.

---

### Task 2: The document takes `sites` and `paths`

**Files:**
- Modify: `kubed/selenium_flow/flows/document.py`: `DOCUMENT_KEYS` (97), `validate` (681-747)
- Modify: `kubed/selenium_flow/flows/library.py`: `summary` (103-118)
- Modify: `kubed/selenium_flow/flows/api.py`: `save_flow` (440-479), `save_one` (217-255), `_build_document_schema` (562-598)
- Modify: `kubed/selenium_flow/spec/schemas.py`: `Flow`, `FlowSummary`, `FlowSaved` (264-340)
- Test: `tests/test_flowdoc.py`, `tests/test_flows.py`, `tests/test_flowapi.py`, `tests/test_openapi.py`
- Regenerate: `tests/golden/tools-on.json`, `tools-off.json` and `openapi.json`; the wiki's generated pages

**Interfaces:**
- Consumes: `places.problems`, `places.SITES`, `places.PATHS`, `places.SITES_DESCRIPTION`, `places.PATHS_DESCRIPTION` (Task 1).
- Produces: `flowdoc.DOCUMENT_KEYS == ("description", "sites", "paths", "parameters", "timeout", "steps")`. `library.summary` carries `sites` and `paths` only when the document has them and `places.problems` finds nothing wrong with them.

- [ ] **Step 1: Write the failing tests.**
  - In `tests/test_flowdoc.py`, with its step schemas, `test_places_are_checked_with_every_other_problem`: a document with `sites: []` and an unknown tool raises `InvalidFlow`, whose `problems` hold both "sites is empty: leave it out to match any site" and the unknown-tool sentence.
  - `test_a_flow_with_places_is_valid`: the spec's brief example, with one real step, passes `validate`.
  - In `tests/test_flows.py`, with its `store`:

```python
def test_a_listing_says_where_a_flow_applies(store):  # ruling 26
    store.save("acme", "login", {"description": "d", "sites": ["localhost:8080"], "paths": ["/login"], "steps": [STEP]})
    store.save("acme", "plain", {"description": "d", "steps": [STEP]})
    by_name = {s["name"]: s for s in store.summaries("acme")}
    assert by_name["login"]["sites"] == ["localhost:8080"] and by_name["login"]["paths"] == ["/login"]
    assert "sites" not in by_name["plain"] and "paths" not in by_name["plain"]

def test_a_hand_edited_place_that_cannot_be_read_is_listed_without_it(store):  # ruling 22
    store.write_text("acme", "odd", "name: odd\nsites: example.com\nsteps: [{tool: navigate, args: {url: 'https://a.test'}}]\n")
    [entry] = store.summaries("acme")
    assert entry["name"] == "odd" and "sites" not in entry
```

  - In `tests/test_flowapi.py`, the test at `:122` already holds `save_flow`'s signature and the document schema to `DOCUMENT_KEYS`, and needs nothing. Add, with that file's HTTP client fixture:
    - `test_a_null_place_over_http_is_absent` (Review Focus 3): `PUT /flows/login` with `{"sites": None, "paths": ["/login"], "steps": [STEP]}` answers 200, and the stored flow has no `sites` key;
    - `test_a_saved_flow_lists_its_keys_in_document_order`: after `save_flow` with `sites`, `paths` and `parameters`, the YAML on disk, filtered to `DOCUMENT_KEYS`, lists `["description", "sites", "paths", "parameters", "steps"]`;
    - `test_save_flow_describes_both_places_for_the_model`: the tool's schema has `properties["sites"]["description"] == places.SITES_DESCRIPTION`, and the same for paths.
  - In `tests/test_openapi.py`: `Flow`, `FlowSummary` and `FlowSaved` each have `sites` and `paths` as arrays of strings. `flow://schema`'s properties include both, with the two descriptions.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_flowdoc.py tests/test_flows.py tests/test_flowapi.py tests/test_openapi.py -v`
Expected: FAIL. The keys are unknown, and a null `sites` is refused.

- [ ] **Step 3: Implement.**
  - `DOCUMENT_KEYS` takes its new order, and the comment above it stays.
  - `validate` does `problems += places.problems(document)` after the timeout check.
  - `summary` adds the two keys, copied, per *Interfaces*.
  - `save_flow` gains `sites: Annotated[list[str] | None, Field(description=places.SITES_DESCRIPTION)] = None` and the same for `paths`, after `description`. It builds `document` in `DOCUMENT_KEYS` order, leaving out `None`s.
  - Its description gains one sentence before the last paragraph: "sites and paths say where the flow applies, so a result that lands there names it in flows_here; a flow with neither is never named."
  - `save_one` drops a `None` `sites` or `paths` as it drops a `None` timeout.
  - The schemas, as *Design* has them.

- [ ] **Step 4: Regenerate and read the diffs**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && python scripts/generate_wiki.py && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS.
- `tools-on.json` and `tools-off.json` show `save_flow`'s two arguments and its sentence, and nothing else.
- `openapi.json` shows the same, plus `sites` and `paths` on `Flow`, `FlowSummary` and `FlowSaved`.
- In `docs/`, only `save_flow.md` and the flow pages built from the schema change.

- [ ] **Step 5: Commit** the code, then the goldens on their own, then the wiki pages inside `docs/` and the pointer: `feat: a flow can declare the sites and paths it applies to`.

---

### Task 3: The store answers what applies to a page

**Files:**
- Modify: `kubed/selenium_flow/flows/store.py`: `FlowStore` (280-451): `__init__`, `_placed`, `flows_here`; new `HINT_URI`, `HINT_CAP`, `LIBRARIES`, `Placed`
- Test: `tests/test_flows.py`

**Interfaces:**
- Consumes: `Places` (Task 1); the document keys (Task 2).
- Produces: `FlowStore.flows_here(workspace: str, url: str) -> list[dict]`, each entry `{name, uri, description, parameters, required}`, plus `"shared": True` for `global`'s. Task 4 hands it to `Workspaces` as `hints`.

- [ ] **Step 1: Write the failing tests** in `tests/test_flows.py`, with its `store`, and with `LOGIN = {"description": "Sign in to the admin panel with an email and password", "sites": ["localhost:8080", "example.com"], "paths": ["/login", "/admin/login"], "parameters": {"type": "object", "properties": {"email": {"type": "string"}, "remember": {"type": "boolean"}}, "required": ["email"]}, "steps": [STEP]}` and `HERE = "http://localhost:8080/login?next=/admin"`:

```python
def test_the_flows_for_a_page_are_the_specs_example(store):  # spec, Examples
    store.save("acme", "login", LOGIN)
    store.save("global", "cookie-banner", {"description": "Dismiss the cookie consent banner", "paths": ["/**"], "steps": [STEP]})
    assert store.flows_here("acme", HERE) == [
        {"name": "login", "uri": "flow://flows/login",
         "description": "Sign in to the admin panel with an email and password",
         "parameters": ["email", "remember"], "required": ["email"]},
        {"name": "cookie-banner", "uri": "flow://flows/cookie-banner",
         "description": "Dismiss the cookie consent banner",
         "parameters": [], "required": [], "shared": True},
    ]

def test_a_flow_with_no_places_is_never_hinted(store):  # ruling 11
    store.save("acme", "plain", {"description": "d", "steps": [STEP]})
    assert store.flows_here("acme", HERE) == []

def test_your_own_flow_hides_the_shared_one_of_its_name(store):  # ruling 13, Review Focus 2
    store.save("global", "login", LOGIN)
    store.save("acme", "login", {"description": "mine", "steps": [STEP]})
    assert store.flows_here("acme", HERE) == []

def test_at_most_ten_own_first_each_by_name(store):  # ruling 17
    for n in range(8):
        store.save("global", f"g{n}", {"paths": ["/**"], "steps": [STEP]})
    for n in range(4):
        store.save("acme", f"o{n}", {"paths": ["/**"], "steps": [STEP]})
    assert [e["name"] for e in store.flows_here("acme", HERE)] == [
        "o0", "o1", "o2", "o3", "g0", "g1", "g2", "g3", "g4", "g5"]

def test_a_warm_answer_reads_no_flow_file(store, monkeypatch):  # ruling 5
    store.save("acme", "login", LOGIN)
    store.flows_here("acme", HERE)
    reads, real = [], Path.read_text
    monkeypatch.setattr(Path, "read_text", lambda self, *a, **k: reads.append(self) or real(self, *a, **k))
    assert store.flows_here("acme", HERE)
    assert reads == []
```

  And `test_any_change_to_either_library_is_seen`, parametrised over five changes, each followed by an assertion on the next `flows_here("acme", HERE)`:
  - a save of a second placed flow: it appears;
  - a delete of `login`: it goes;
  - `write_text` of `login` with `paths: [/other]`: it goes;
  - a save into `global`: it appears;
  - a delete from `global`: it goes.

  Then:
  - `test_an_unreadable_place_is_logged_once_and_never_hinted` (ruling 22), with `caplog`: a hand-written `sites: example.com` flow is not hinted on two calls, and the warning "is never hinted: its sites or paths cannot be read" appears once, without `example.com` in it;
  - `test_the_hint_uri_is_the_flow_resource`: `flowstore.HINT_URI == flowapi.FLOW_URI`;
  - `test_what_comes_back_is_the_callers`: mutating a returned entry's `parameters` does not change the next answer.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_flows.py -v`
Expected: the new tests FAIL, `flows_here` does not exist; the rest pass.

- [ ] **Step 3: Implement** as *Design* has it. The docstring on `flows_here` cites rulings 5, 13, 16, 17 and 22.

- [ ] **Step 4: Run the suite**

Run: `pytest && ruff check .`
Expected: PASS.

- [ ] **Step 5: Commit** `feat: the flow store answers which flows apply to a page`.

---

### Task 4: Results hint the flows for their page

**Files:**
- Modify: `kubed/selenium_flow/workspace/workspaces.py`:
  - `__init__` (329-368), `describe` (375-456), `settle` (914-963), `open_browser` (1170-1175), `_held` (1177-1194), `touch` (1291-1325);
  - new `_touch` and `_hinted`
- Modify: `kubed/selenium_flow/flows/api.py`: `run_for` (656, 701-702, 747)
- Modify: `kubed/selenium_flow/server.py:226-238`
- Modify: `kubed/selenium_flow/core/capabilities.py`: `FLOW_HINT`, `FLOWS_HINT` and `FLOWS_HINT_DESCRIPTION` after `PAGE_HINT` (157); `_page` (160-169); `open_session`'s response (397-398)
- Modify: `kubed/selenium_flow/spec/schemas.py`: `current_workspace` (28-149), `FlowRun` (341-433)
- Test: `tests/test_workspaces.py`, `tests/test_history.py`, `tests/test_openapi.py`
- Regenerate: `tests/golden/openapi.json`; the wiki's generated pages

**Interfaces:**
- Consumes: `urls.page_key` (Task 1); `FlowStore.flows_here` (Task 3).
- Produces:
  - `Workspaces(..., hints=None)` and `Workspaces.hints`;
  - `settle(..., since: str | None = None, hint: bool = True)`;
  - `_touch(name, *urls, browser=None, since=None) -> tuple[dict | None, str | None]`;
  - `_hinted(name, url) -> list[dict]`;
  - `capabilities.FLOWS_HINT`.

  `touch` is unchanged in signature and answer.

- [ ] **Step 1: Write the failing tests.** In `tests/test_workspaces.py`, with `NAMED`, `manager` and `RecordingActions`:

```python
LOGIN_HINT = {"name": "login", "uri": "flow://flows/login", "description": "d", "parameters": ["email"], "required": ["email"]}

def hinting(asked=None):
    m = manager(RecordingActions())
    def hints(name, url):
        if asked is not None:
            asked.append(url)
        return [LOGIN_HINT] if "/login" in url else []
    m.hints = hints
    m.remember(NAMED, "abc", "http://localhost:8080/")
    return m

def test_a_new_page_hints_the_flows_there():  # rulings 6, 12
    m = hinting()
    result = {"url": "http://localhost:8080/login?next=/admin"}
    m.settle(NAMED, result, browser="abc")
    assert result["flows_here"] == [LOGIN_HINT]

def test_a_query_change_is_not_a_new_page():  # ruling 18
    asked = []
    m = hinting(asked)
    m.settle(NAMED, {"url": "http://localhost:8080/login?next=/admin"}, browser="abc")
    result = {"url": "http://localhost:8080/login?next=/billing#x"}
    m.settle(NAMED, result, browser="abc")
    assert "flows_here" not in result and len(asked) == 1

def test_a_new_page_with_nothing_for_it_carries_no_field():  # ruling 15
    m = hinting()
    result = {"url": "http://localhost:8080/about"}
    m.settle(NAMED, result, browser="abc")
    assert "flows_here" not in result

def test_a_withheld_page_never_hints():  # ruling 6
    m = hinting()
    result = {"url": "http://localhost:8080/login?q=secret"}
    m.settle(NAMED, result, browser="abc", url=None)
    assert "flows_here" not in result

def test_another_browsers_page_never_hints():
    m = hinting()
    result = {"url": "http://localhost:8080/login"}
    m.settle(NAMED, result, browser="old")
    assert "flows_here" not in result

def test_a_page_that_does_not_parse_answers_as_ever():  # Review Focus 1
    m = hinting()
    result = {"url": "http://localhost:99999/login", "title": "t"}
    m.settle(NAMED, result, browser="abc")
    assert result == {"url": "http://localhost:99999/login", "title": "t"}

def test_a_hint_that_fails_leaves_the_result_alone(caplog):  # ruling 24
    m = hinting()
    m.hints = lambda name, url: 1 / 0
    result = {"url": "http://localhost:8080/login"}
    m.settle(NAMED, result, browser="abc")
    assert "flows_here" not in result and "ZeroDivisionError" in caplog.text

def test_with_no_flow_store_nothing_is_hinted():
    m = manager(RecordingActions())
    m.remember(NAMED, "abc", "http://localhost:8080/")
    result = {"url": "http://localhost:8080/login"}
    m.settle(NAMED, result, browser="abc")
    assert "flows_here" not in result
```

  Then:
  - `test_open_session_hints_for_the_page_it_opened_on` (ruling 19): a manager with `hints` set and no record calls `open_browser(Caller(NAMED), url="http://localhost:8080/login")` and gets `flows_here == [LOGIN_HINT]`. A second `open_browser(Caller(NAMED))` with no arguments, back on the same page, hints again.
  - `test_an_open_that_lost_the_race_hints_for_the_held_page`: `_held(NAMED)` on a record at `/login` carries the hint.
  - `test_the_status_names_the_flows_for_its_page` (ruling 25): `describe(Caller(NAMED))` on a record at `/login` carries `flows_here`, and on one at `/about` carries none.

  In `tests/test_history.py`, beside `run_reporting`, a variant that sets `workspaces.hints` before the run and lets the canned `run_one` call `kw["before_save"]`:

```python
def test_a_run_hints_from_where_it_ended_against_where_it_began(monkeypatch):  # ruling 20
    workspaces, report = run_hinting(monkeypatch, {"status": "ok", "steps": [
        {"n": 1, "ok": True, "url": "https://start.test/login"}], "url": "https://start.test/login"})
    assert report["flows_here"] == [LOGIN_HINT]

def test_a_run_that_saved_and_came_back_hints_nothing(monkeypatch):  # Review Focus 5
    workspaces, report = run_hinting(monkeypatch, {"status": "ok", "steps": [
        {"n": 1, "ok": True, "url": "https://start.test/login"},
        {"n": 2, "ok": True, "url": "https://start.test/"}], "url": "https://start.test/"},
        flush=["https://start.test/login"])
    assert "flows_here" not in report
```

  `run_hinting` opens at `https://start.test/`. Its canned `run_one` calls `kw["before_save"](flush)` when `flush` is given, and it returns the report `run_for` answered. A third test, `test_the_flush_before_a_save_never_hints`, wraps `workspaces.settle` to record its `hint` keyword and asserts the flush's is `False`.

  In `tests/test_openapi.py`:

```python
def test_every_page_report_publishes_flows_here():  # ruling 7
    missing = [row.name for row in CAPABILITIES
               if "url" in row.response.get("properties", {}) and "flows_here" not in row.response["properties"]]
    assert missing == []
    assert RESPONSES["current_workspace"]["properties"]["flows_here"]["items"] == FLOW_HINT
    assert FLOW_SCHEMAS["FlowRun"]["properties"]["flows_here"] is FLOWS_HINT
    assert FLOWS_HINT["maxItems"] == 10
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_workspaces.py tests/test_history.py tests/test_openapi.py -v`
Expected: the new tests FAIL; there is no `hints`, and no `flows_here` anywhere. The rest pass.

- [ ] **Step 3: Implement** as *Design* has it, in this order:
  1. `_touch`, `touch` and `_hinted`;
  2. `settle`;
  3. `open_browser`, `_held` and `describe`;
  4. `run_for`;
  5. `server.py`;
  6. the shapes.

  `settle`'s docstring gains a paragraph: the hint is decided by the touch inside the store's `fn` and asked for outside it, never for a withheld page, a step or a flush (rulings 6, 20, 24).

- [ ] **Step 4: Regenerate and read the diffs**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && python scripts/generate_wiki.py && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS.
- `openapi.json` gains `flows_here` on every page-reporting response, on `open_session`, on `FlowRun` and on the current-workspace status, and nothing else.
- `flow-reports.json`, `tools-*.json` and `admin-*.json` do not change: no fixture there has flows with places.
- The wiki's action pages gain the field's row.

- [ ] **Step 5: Commit** the code, then the golden on its own, then the wiki pages inside `docs/` and the pointer: `feat: a result that lands on a page names the flows that apply there`.

---

### Task 5: What a model, an operator and a maintainer read

**Files:**
- Modify: `skills/selenium-flow/SKILL.md`: a new paragraph after "Call `open_session` once, first." (31-37)
- Modify: `skills/selenium-flow/references/FLOWS.md`: the loop's step 3 (24-26), and a new section `## Where a flow applies` after `## Parameters: what varies between runs`
- Modify: `README.md`, in `## 🔁 Flows — do it once, run it forever` (155)
- Modify: `AGENTS.md`: a new section `## A flow knows where it applies` after `### Everything to read is a resource, named by its URI` (before 875)
- Modify: `CHANGELOG.md` (`## [Unreleased]`)
- Test: `tests/test_skill.py`, `tests/test_readme.py`

**Interfaces:**
- Consumes: the field and keys of Tasks 2-4, by name.

- [ ] **Step 1: Write the content.**
  - **SKILL.md**, a paragraph headed in bold like its neighbours, under 500 lines in all:

    > **When a result names `flows_here`, a saved flow fits this page.** Run it with `run_flow` when its description is the task you were given and you have every name in its `required`: reading it first costs a call for nothing, and a failed run says what to read. Read its `uri` first when the description is unclear, a parameter is one you cannot fill, or it would write something you were not asked to write. Never run one just because it is there: it fits the page, not necessarily your task. `workspace://current` lists the same for the page you are on.

  - **FLOWS.md, step 3** gains: "Give it `sites` and `paths` too, so the next agent on that page is told it exists."
  - **FLOWS.md's new section** holds:
    - the brief's two-environment example as YAML;
    - one line each for what a site and a path match, the same rules as `SITES_DESCRIPTION` and `PATHS_DESCRIPTION`;
    - "Leave either out to match any; leave both out and the flow is never named in `flows_here` — every flow saved before this is in that state until someone adds them.";
    - "They are for finding a flow, never a boundary: a run is never refused for being elsewhere, and a secret's `allowed_urls` is what keeps a password on its site."
  - **README**, one paragraph in the flows section: a flow declares `sites` and `paths`, and a result landing there names it in `flows_here`, with the field's one-entry JSON from the spec's brief.
  - **AGENTS.md, the new section**, in this file's voice:

    > A flow's `sites` and `paths` are discovery, never a leash (spec 2026-11-12-flow-sites-paths, ruling 8): nothing refuses a run for being elsewhere, and nothing is hidden from `flow://flows`. A flow with neither is never hinted (ruling 11), so a library saved before them stays quiet. The hint is decided in `Workspaces.settle`: `_touch` compares `urls.page_key` before and after inside the store's `fn`, and `hints` — `FlowStore.flows_here`, handed in by `server.py` so `workspace/` imports nothing from `flows/` — is called outside it, and a failure there is logged and never fails the call. Its cache is keyed on each library's `revision()`, with no TTL. `flows/places.py` and the secret leash never share code: `test_the_matcher_and_the_leash_share_no_code` says so, because a site matching any port is right for finding a flow and wrong for typing a password.

  - **CHANGELOG**, under `## [Unreleased]`, the spec's line, word for word: `` - A flow can declare the `sites` and `paths` it applies to, and a result that lands on one of them names it in `flows_here`. ``

- [ ] **Step 2: Check the words against the tests**

Run: `pytest tests/test_skill.py tests/test_readme.py tests/test_wiki.py -v`
Expected: PASS: SKILL.md is under 500 lines, and every reference it names exists.

- [ ] **Step 3: Run every check**

Run: `pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS.

- [ ] **Step 4: Commit** `docs: flows_here, and saving a flow with sites and paths`, then `chore: changelog for flow sites and paths`.
