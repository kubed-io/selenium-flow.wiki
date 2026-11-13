# Hash routes: one definition of a page, and flows placed by screen: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A page is host, port, path and hash route. `flows_here` hints on a route change, `url=` moves between routes, History keeps a route, and a flow's `paths` can name a route after `#`. The Move to global dialog says when a flow will never be hinted.

**Architecture:** `urls.route_of` is the one reading of a route. `urls.page_key` carries it, so the hint (`Workspaces._touch`) and the matcher (`Places.applies`) move together. `urls.same_page` is `ensure_url`'s comparison, and `urls.page_of` keeps the route for History and the hand-back. `flows/places.py` splits a path entry at `#` into two `PathGlob`s. The admin UI's move dialog gains one conditional sentence.

**Tech Stack:** Python 3.11+, `urllib.parse`, pytest; Svelte 5 and vitest for the one UI change.

**Spec:** `docs/superpowers/specs/2026-11-13-hash-routes-design.md`, rulings 1-14. The spec is the design. This plan adds only the order of work and the tests.

## Design

The spec's *Design* section holds the signatures, the route table, the refusal sentences and the copy. The plan settles two more things:

- **Task order.** Task 1 moves every reading of "a page" onto the route at once (`page_key`, `same_page`, `page_of`). The hint, `ensure_url` and History therefore change in one reviewable step. `Places.applies` changes only to unpack four names, and still ignores the route until Task 2 teaches `paths` to name one.
- **The existing sentences that change.** In `tests/test_places.py`, the `'/login?next=/a'` row now reads "has a query; write /login: …". The `'/a#top'` row now reads "has a fragment that is not a route; write /a: …". These are rewritten rows, not new ones.

## Global Constraints

- Python 3.11 is the floor.
- `urls.route_of`, `urls.page_key` and `urls.same_page` never raise, because `page_key` runs inside the store's `fn`.
- `flows/places.py` still imports nothing from `secrets`, and `secrets` nothing from it (`test_the_matcher_and_the_leash_share_no_code`).
- Path and route matching stays regex-free (`PathGlob`). `test_a_pattern_cannot_stall_the_hint` keeps passing.
- A fragment that is not a route (`#section`, `#access_token=…`) is never matched, never hinted on, and never kept below the top history entry.
- No SPA detection, and no BiDi (spec ruling 1).
- Every published shape that moves is a golden. Regenerate with `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, read the diff, and commit the goldens on their own (`CONTRIBUTING.md`).
- Wiki pages are regenerated with `python scripts/generate_wiki.py`, and `tests/test_wiki.py` passes. The wiki is the `docs/` submodule: commit inside it, then the pointer here.
- No new integration flow (AGENTS.md: less is more).
- Never commit `openapi.yaml` or `kubed/selenium_flow/http/static/`.
- The checks, as CI runs them:
  - Python (`test.yml`): `ruff check .` and `pytest`.
  - OpenAPI (`quality.yml`): `python scripts/generate_openapi.py` succeeds.
  - Changelog (`pr.yml`): a new line under `## [Unreleased]`.
  - UI (Task 3): `npm --prefix ui ci && npm --prefix ui run build`, then `npm --prefix ui run test`, `npm --prefix ui run check` and `npm --prefix ui run lint`.

## Review Focus

1. **Penpot moving between two files** (`#/workspace?team-id=T&file-id=A` → `…file-id=B`) through `extract(url=…)`. A person expects the browser to open file B, not to read file A (spec ruling 11). The same move made by a click hints nothing, because the route is the same. Task 1 tests both.
2. **An OAuth implicit-flow return** (`/cb#access_token=…`). A person expects it never to be treated as a route, never hinted on, and gone from every history entry below the top. Tasks 1 and 2 test it.
3. **A hashbang app** (`#!/a`) with a flow written `/#/a`, or the reverse. A person expects the flow to match. In History the `!` stays, so the link still opens (spec ruling 13). Tasks 1 and 2 test both.
4. **`url=https://app/` while the app is on `#/dashboard`.** A person who named the root page expects it to be opened, not the dashboard read (spec ruling 12). Task 1 tests it.
5. **`url="about:blank"` on a blank page**, which has no page key. A person expects no navigation, as today. Task 1 tests it through `same_page`.

---

### Task 1: One definition of a page

**Files:**
- Modify: `kubed/selenium_flow/urls.py`: `route_of` (new, beside `page_key`); `page_key` (55-77); `page_of` (87-89); `same_page` (new, after `normalize_url`)
- Modify: `kubed/selenium_flow/core/browser.py`: `ensure_url` (834-850) and its import (46)
- Modify: `kubed/selenium_flow/flows/places.py`: `Places.applies` (68-77), to unpack four names and ignore the route for now
- Modify: `kubed/selenium_flow/core/capabilities.py`: `FLOWS_HINT_DESCRIPTION` (167-171)
- Modify: `kubed/selenium_flow/workspace/workspaces.py`: the `_touch` docstring (1374-1381)
- Modify: `plugin/skills/selenium-flow/references/INTERACTION.md`: lines 103-104
- Modify: `AGENTS.md`, *Site data*: "below it a URL keeps its origin and path" becomes "origin, path and hash route (never the route's query)"
- Test: `tests/test_urls.py`, `tests/test_places.py` (`test_page_key_reads_host_port_and_path`), `tests/test_history.py`, `tests/test_workspaces.py`
- Regenerate: `tests/golden/openapi.json`; the wiki's action pages

**Interfaces:**
- Produces:
  - `urls.route_of(url: str | None) -> str | None`
  - `urls.page_key(url: str | None) -> tuple[str, int, str, str | None] | None`
  - `urls.same_page(a: str, b: str) -> bool`
  - `urls.page_of(url: str) -> str`, which now keeps a route

  All four are as the spec's *Design* has them. Task 2 reads the fourth member of `page_key`.

- [ ] **Step 1: Write the failing tests.** In `tests/test_urls.py`:

```python
@pytest.mark.parametrize("url, route", [
    ("https://p.test/", None),
    ("https://p.test/#", None),
    ("https://p.test/#top", None),
    ("https://p.test/cb#access_token=x&state=1", None),
    ("https://p.test/#!", None),
    ("https://p.test/#!top", None),
    ("https://p.test/#/", ""),
    ("https://p.test/#!/", ""),
    ("https://p.test/#/?x=1", ""),
    ("https://p.test/#/auth/login", "/auth/login"),
    ("https://p.test/#!/auth/login/", "/auth/login"),
    ("https://p.test/#/auth/login?next=/a", "/auth/login"),
    ("http://[::1/#/a", None),
    (None, None),
])
def test_a_route_is_a_fragment_shaped_like_a_path(url, route):  # rulings 1, 6
    assert urls.route_of(url) == route

def test_the_page_key_carries_the_route():  # ruling 2
    assert urls.page_key("https://P.test/#/workspace?file-id=1") == ("p.test", 443, "", "/workspace")
    assert urls.page_key("https://p.test/docs/#top") == ("p.test", 443, "/docs", None)

@pytest.mark.parametrize("url, kept", [
    ("https://u:p@p.test/#/workspace?team-id=T", "https://p.test/#/workspace"),
    ("https://p.test/app/#!/settings/", "https://p.test/app/#!/settings/"),
    ("https://a.test/cb#access_token=x", "https://a.test/cb"),
    ("https://a.test/docs?q=1#top", "https://a.test/docs"),
])
def test_page_of_keeps_a_route_as_written_without_its_query(url, kept):  # rulings 9, 13
    assert urls.page_of(url) == kept

@pytest.mark.parametrize("a, b, same", [
    ("https://p.test/#/auth/login", "https://p.test/#/dashboard", False),
    ("https://p.test/#/auth/login", "https://p.test/#!/auth/login/", True),
    ("https://p.test/docs#section", "https://p.test/docs#other", True),
    ("https://p.test/docs", "https://p.test/docs/#top", True),
    ("https://p.test/#/dashboard", "https://p.test/", False),                    # ruling 12, Review Focus 4
    ("https://p.test/#/", "https://p.test/", True),                              # ruling 12, the root route
    ("https://p.test/#/?x=1", "https://p.test/", False),
    ("https://p.test/#/workspace?file-id=A", "https://p.test/#/workspace?file-id=B", False),  # ruling 11
    ("https://p.test/a?p=1", "https://p.test/a", False),
    ("https://P.test:443/a", "https://p.test/a", True),
    ("https://u:p@p.test/a", "https://p.test/a", False),                      # ruling 12, userinfo (Dr K)
    ("https://u:p@p.test/a", "https://u:p@p.test/a/", True),
    ("about:blank", "about:blank", True),                                        # Review Focus 5
    ("about:blank", "https://p.test/", False),
])
def test_one_page_for_url(a, b, same):
    assert urls.same_page(a, b) is same
    assert urls.same_page(b, a) is same

def test_ensure_url_moves_between_routes_and_not_between_anchors(monkeypatch):  # Review Focus 1
    went = []
    monkeypatch.setattr(browser, "go", lambda driver, url: went.append(url))
    driver = SimpleNamespace(current_url="https://p.test/#/auth/login")
    assert browser.ensure_url(driver, "https://p.test/#/dashboard/recent") is True
    driver.current_url = "https://p.test/#/workspace?file-id=A"
    assert browser.ensure_url(driver, "https://p.test/#/workspace?file-id=B") is True
    driver.current_url = "https://p.test/docs#section"
    assert browser.ensure_url(driver, "https://p.test/docs#other") is False
    assert went == ["https://p.test/#/dashboard/recent", "https://p.test/#/workspace?file-id=B"]
```

  `browser` is `kubed.selenium_flow.core.browser`.

  In `tests/test_places.py`, `test_page_key_reads_host_port_and_path` expects `("localhost", 8080, "/login", None)` and `("example.com", 443, "", None)`.

  In `tests/test_history.py`:

```python
def test_below_the_top_a_route_stays_and_a_token_goes():  # rulings 4, 9; Review Focus 2
    record = Workspace().visited("https://p.test/#/workspace?file-id=F", now=1.0)
    record = record.visited("https://o.test/cb#access_token=T", now=2.0)
    record = record.visited("https://q.test/#!/home", now=3.0)
    assert [v["url"] for v in record.history] == [
        "https://q.test/#!/home", "https://o.test/cb", "https://p.test/#/workspace"]
```

  In `tests/test_workspaces.py`, beside `test_a_query_change_is_not_a_new_page`, with `hinting`:

```python
def test_a_route_change_is_a_new_page():  # ruling 2
    m = hinting()
    m.settle(NAMED, {"url": "http://localhost:8080/#/dashboard"}, browser="abc")
    result = {"url": "http://localhost:8080/#/auth/login"}
    m.settle(NAMED, result, browser="abc")
    assert result["flows_here"] == [LOGIN_HINT]

@pytest.mark.parametrize("first, then", [
    ("http://localhost:8080/login#a", "http://localhost:8080/login#b"),
    ("http://localhost:8080/#/auth/login?x=1", "http://localhost:8080/#/auth/login?x=2"),
    ("http://localhost:8080/login", "http://localhost:8080/login#access_token=T"),
])
def test_an_anchor_or_a_route_query_is_not_a_new_page(first, then):  # rulings 1, 2
    asked = []
    m = hinting(asked)
    m.settle(NAMED, {"url": first}, browser="abc")
    result = {"url": then}
    m.settle(NAMED, result, browser="abc")
    assert "flows_here" not in result and len(asked) == 1
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_urls.py tests/test_places.py tests/test_history.py tests/test_workspaces.py -v`
Expected: the new tests FAIL. `route_of` and `same_page` do not exist, `page_key` has three members, and `page_of` drops the route. Everything else passes.

- [ ] **Step 3: Implement** the four `urls` functions as the spec's *Design* has them. Then:
  - `ensure_url` calls `same_page`, and its docstring names what a page is;
  - `Places.applies` unpacks `host, port, path, _route`;
  - `FLOWS_HINT_DESCRIPTION` reads "(host, port, path or hash route)";
  - the `_touch` docstring says "host, port, path or route";
  - INTERACTION.md's paragraph becomes: "`url=` compares host, port, path, hash route and query: `/x`, `/x/` and `/x#top` are one page, `/#/a` and `/#/b` are two, and so are `/x?p=1` and `/x`. A route's own query counts too (`#/w?file-id=1`), and `url=https://app/` from `#/dashboard` opens the root page.";
  - AGENTS.md's *Site data* line, as listed under *Files*.

  `normalize_url` stays: it is `same_page`'s fallback, and `tests/test_coercion.py` still holds it.

- [ ] **Step 4: Regenerate and read the diffs**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && python scripts/generate_wiki.py && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS.
- `openapi.json` changes only in `flows_here`'s description.
- In `docs/`, only the action pages' `flows_here` row changes.

- [ ] **Step 5: Commit** the code, then the golden on its own, then the wiki pages inside `docs/` and the pointer: `feat: a page is host, port, path and hash route`.

---

### Task 2: `paths` can name a hash route

**Files:**
- Modify: `kubed/selenium_flow/flows/places.py`:
  - `PATHS_DESCRIPTION` (32-36);
  - `Places.paths` and `applies` (52, 68-77);
  - `_path_problem` (207-225);
  - new `PathEntry`, and `_entry(entry) -> PathEntry` beside `_path` (292-300)
- Modify: `plugin/skills/selenium-flow/references/FLOWS.md`, *Where a flow applies* (167-197)
- Modify: `AGENTS.md`, *A flow knows where it applies*
- Modify: `CHANGELOG.md` (`## [Unreleased]`)
- Test: `tests/test_places.py`, `tests/test_flowapi.py`
- Regenerate: `tests/golden/tools-on.json`, `tools-off.json` and `openapi.json`; the wiki's `save_flow` and flow schema pages

**Interfaces:**
- Consumes: the four-member `urls.page_key` (Task 1).
- Produces: `places.PathEntry(path: PathGlob, route: PathGlob | None)` with `matches(path: str, route: str | None) -> bool`, and `Places.paths: tuple[PathEntry, ...] | None`. Nothing outside `places.py` reads them.

- [ ] **Step 1: Write the failing tests** in `tests/test_places.py`:

```python
PENPOT = {"sites": ["penpot.example"], "paths": ["/#/auth/*"]}

@pytest.mark.parametrize("document, url, applies", [
    (PENPOT, "https://penpot.example/#/auth/login", True),
    (PENPOT, "https://penpot.example/#/dashboard/recent", False),
    (PENPOT, "https://penpot.example/#/auth/login?next=/x", True),
    (PENPOT, "https://penpot.example/", False),
    (PENPOT, "https://penpot.example/#auth", False),
    ({"paths": ["/#!/auth/*"]}, "https://t/#/auth/login", True),       # Review Focus 3
    ({"paths": ["/#/auth/*"]}, "https://t/#!/auth/login", True),
    ({"paths": ["/#/"]}, "https://t/#/", True),
    ({"paths": ["/#/"]}, "https://t/", False),
    ({"paths": ["/#/"]}, "https://t/#/dashboard", False),
    ({"paths": ["/app/#/settings/**"]}, "https://t/app/#/settings", True),
    ({"paths": ["/app/#/settings/**"]}, "https://t/app/#/settings/a/b", True),
    ({"paths": ["/app/#/settings/**"]}, "https://t/#/settings", False),
    ({"paths": ["/"]}, "https://t/#/workspace?file-id=1", True),       # ruling 3
    ({"paths": ["/"]}, "https://t/#/auth/login", True),
    ({"paths": ["/#/**"]}, "https://t/#access_token=x", False),        # Review Focus 2
    ({"paths": ["/#/**"]}, "https://t/", False),
])
def test_where_a_flow_applies_by_route(document, url, applies):
    assert Places.parse(document).applies(url) is applies
```

  Add these rows to `test_problems_say_what_to_write`:

```python
    ({"paths": ["#/auth/*"]}, "paths: '#/auth/*' must start with /; write /#/auth/* for a route on the root path"),
    ({"paths": ["/#/a#b"]}, "paths: '/#/a#b' has more than one #; write one, before the route, as in /#/auth/*"),
    ({"paths": ["/a#top"]}, "paths: '/a#top' has a fragment that is not a route; write /a: only a fragment starting with / or !/ is matched"),
    ({"paths": ["/#"]}, "paths: '/#' has a fragment that is not a route; write /: only a fragment starting with / or !/ is matched"),
    ({"paths": ["/login?next=/a#top"]}, "paths: '/login?next=/a#top' has a fragment that is not a route; write /login: only a fragment starting with / or !/ is matched"),
    ({"paths": ["/login?next=/a"]}, "paths: '/login?next=/a' has a query; write /login: a path matches whatever query follows it"),
    ({"paths": ["/#/workspace?team-id=1"]}, "paths: '/#/workspace?team-id=1' has a query; write /#/workspace: a path matches whatever query follows it"),
    ({"paths": ["/a?x#/b"]}, "paths: '/a?x#/b' has a query; write /a#/b: a path matches whatever query follows it"),
    ({"paths": ["/#/a**"]}, "paths: '/#/a**' has ** inside a segment; ** stands alone between slashes, as in /docs/**"),
    ({"paths": ["/#!//a"]}, "paths: '/#!//a' has an empty segment (//)"),
```

  The rows above replace the two existing `'/login?next=/a'` and `'/a#top'` rows. Add `{"paths": ["/#/auth/*", "/app/#/settings/**", "/#!/a", "/#/"]}` to `test_good_documents_have_no_problems`. Add this row to `test_a_pattern_cannot_stall_the_hint`: `("/#/*a*a*a*a*a*a*a*b", "https://t/#/" + "a" * 60, False)`.

  In `tests/test_flowapi.py`, beside `test_save_flow_describes_both_places_for_the_model`:

```python
async def test_save_flow_says_a_placeless_flow_is_never_named(flow_server):  # ruling 5
    tool = await flow_server.mcp.get_tool(flowapi.SAVE_TOOL)
    assert "a flow with neither is never named" in tool.description
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_places.py tests/test_flowapi.py -v`
Expected: the route rows and the new sentences FAIL, because every `#` is refused today. `test_save_flow_says_a_placeless_flow_is_never_named` already PASSES: it pins a sentence that is already there.

- [ ] **Step 3: Implement** `PathEntry`, `_entry`, `applies` and `_path_problem` as the spec's *Design* has them, with its table's checks in its order. Use the spec's `PATHS_DESCRIPTION` word for word. The module docstring gains one sentence: a path entry may name a hash route after `#`, which is matched as a second path (spec 2026-11-13-hash-routes).

  Then the words:
  - **FLOWS.md.** "different host, port or path" becomes "different host, port, path or hash route". In the path bullet, "The query and fragment are ignored." becomes "The query is ignored, and so is any fragment that is not a route." The bullet then gains: "For an app that routes after `#`, add the route: `/#/auth/*`, `/app/#/settings/**`; `#!/` is the same as `#/`. An entry without `#` matches every screen, so `/` covers a whole hash-routed app." After the existing example, add a second one:

    ```yaml
    name: penpot-login
    description: Sign in to Penpot with an email and password
    sites: [penpot.example]
    paths: ["/#/auth/*"]
    steps: [...]
    ```

  - **AGENTS.md**, *A flow knows where it applies*, a sentence after the first: "A page is host, port, path and hash route (`urls.page_key`, `urls.route_of`: a fragment starting with `/` or `!/`), one definition shared by matching, the hint and `ensure_url` (`urls.same_page`); any other fragment is never read (spec 2026-11-13-hash-routes)."
  - **CHANGELOG**, under `## [Unreleased]`: `` - A flow's `paths` can name a hash route (`/#/auth/*`), and `url=` moves between hash routes. ``

- [ ] **Step 4: Regenerate and read the diffs**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && python scripts/generate_wiki.py && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS.
- `tools-on.json`, `tools-off.json` and `openapi.json` change only in `PATHS_DESCRIPTION`.
- In `docs/`, only `save_flow.md` and the flow schema pages change.

- [ ] **Step 5: Commit** the code and words, then the goldens on their own, then the wiki pages inside `docs/` and the pointer: `feat: a flow's paths can name a hash route`.

---

### Task 3: Move to global says a placeless flow is never hinted

**Files:**
- Modify: `ui/src/lib/types.ts`: `FlowDoc` (97-105) gains `sites?: unknown` and `paths?: unknown`
- Modify: `ui/src/admin/FlowsPane.svelte`: `move()` (108-120), `moveBody` (137)
- Test: `ui/src/admin/FlowsPane.test.ts`

**Interfaces:**
- Consumes: the flow document as `GET /admin/workspaces/{key}/flows/{name}` serves it, which carries `sites` and `paths` when they are written.

- [ ] **Step 1: Write the failing tests** in `FlowsPane.test.ts`, beside `Move and Delete say where…`, with `setup`, `found` and `DOC`. `DOC` declares neither key.

```ts
const NEVER = 'It has no sites or paths, so it is never named in flows_here.'

async function moveSheet(container: HTMLElement) {
  await vi.waitFor(() => found(container, '[data-move]'))
  await fireEvent.click(container.querySelector('[data-move]')!)
  return document.querySelector('.modal') as HTMLElement
}

test('Move to global says a flow with no sites or paths is never hinted', async () => {
  const { container } = setup()
  expect(await moveSheet(container)).toHaveTextContent(NEVER)
})

test('Move to global says nothing of hints for a placed flow, or out of global', async () => {
  for (const doc of [{ ...DOC, paths: ['/#/auth/*'] }, { ...DOC, sites: ['penpot.example'] }, { ...DOC, shared: true }]) {
    const { container, unmount } = setup({ 'GET /admin/workspaces/k/flows/login': { body: doc } })
    expect(await moveSheet(container)).not.toHaveTextContent(NEVER)
    unmount()
  }
})
```

  The existing `Move and Delete say where…` assertion is a substring, so it still holds.

- [ ] **Step 2: Run them to see them fail**

Run: `npm --prefix ui ci && npm --prefix ui run test -- FlowsPane`
Expected: the first new test FAILS. The second passes already. The rest pass.

- [ ] **Step 3: Implement.**
  - `move()` passes `placeless: doc.sites == null && doc.paths == null` in `data`.
  - `moveBody`'s data type gains `placeless: boolean`.
  - The global branch adds `<p>It has no sites or paths, so it is never named in flows_here.</p>` after its paragraph when `d.placeless`. There is no whitespace between the tags, as the snippet already does.

- [ ] **Step 4: Run every UI check**

Run: `npm --prefix ui run build && npm --prefix ui run test && npm --prefix ui run check && npm --prefix ui run lint`
Expected: PASS, with no warnings from `svelte-check`.

Then: `pytest && ruff check .`
Expected: PASS. The build output is gitignored and never committed.

- [ ] **Step 5: Commit** `feat: Move to global says when a flow is never hinted`.
