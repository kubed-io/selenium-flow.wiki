# Hash routes: one definition of a page, and flows placed by screen

> **History.** Shipped in #137 (part of #134). What it asked for now lives in the living spec:
> [saved-flows](../specs/saved-flows.md) (FLOW-19 to FLOW-29). The rulings hold as follows: what a
> route is and `route_of` (1, 6) in FLOW-23; a path entry with `#` matching path plus route, and
> its edge cases (3, 8) in FLOW-22 and FLOW-23; the save refusals that name the fix (7) in FLOW-24;
> a route change being a new page that hints (2) in FLOW-27; placeless flows said to be never hinted
> (5) in FLOW-19. History and reopen keeping a route (4, 9, 13) are in
> [site-data](../specs/site-data.md) (SITE-44), and `url=` comparing the route and its query (2, 11,
> 12) is in [browser-actions](../specs/browser-actions.md). The Move to global line (10) is in the
> admin UI's spec.
> **Overtaken:** nothing; it revised rulings 10, 18, 21 and 23 of
> [flow-sites-paths](2026-11-12-flow-sites-paths-design.md), which now read as it says.


**Status: SETTLED 2026-11-13, issue #137 (part of #134). Rulings 1-5 are Dr K's,
from the #134 thread of 11-13. Rulings 6-10 are the agent's calls from the issue,
which Dr K approved with it. Rulings 11-14 are this spec's calls. Each one says
what it costs if it is wrong, and they settle with the plan's `plan approved`
label.** This spec revises rulings 10, 18, 21 and 23 of
[spec 2026-11-12-flow-sites-paths](2026-11-12-flow-sites-paths-design.md).
Where the two disagree, this spec wins. *Overrides* lists each disagreement.
Ruling 8 of that spec is unchanged: places are for discovery and never a leash,
and `flows/places.py` shares no code with the secret leash.

## Brief

On a hash-routed app the route is in the URL's fragment. Penpot's screens are
`/#/auth/login`, `/#/dashboard/…` and `/#/workspace?…`, and every one of them
has the path `/`. Everywhere the server decides what "a page" is, it ignores the
fragment, and that breaks three things:

- **A flow cannot be placed by screen.** `paths` matches the path only, so
  `flows_here` names every Penpot flow or none.
- **Moving between screens never hints.** A change to the fragment alone counts
  as the same page.
- **`url=` does not move between screens.** Called while on `#/auth/login`,
  `extract(url="https://penpot.example/#/dashboard")` quietly reads the login
  screen.

So a page becomes host, port, path and **route**, where a route is a fragment
shaped like one. A `paths` entry can name a route after `#`:

```yaml
name: penpot-login
description: Sign in to Penpot with an email and password
sites: [penpot.example]
paths: ["/#/auth/*"]
steps: [...]
```

This flow is named in `flows_here` on `https://penpot.example/#/auth/login`, and
not on `/#/dashboard/recent`.

## Research that shaped it

Checked against the code on 2026-11-13.

- **`urls.page_key`** (`urls.py:55`) returns `(host, port, path)`. Three things
  read it:
  - `Places.applies` (`flows/places.py:68`), which unpacks it into three names;
  - the page-change test in `Workspaces._touch` (`workspace/workspaces.py:1390-1393`);
  - `tests/test_places.py`, which pins its shape.
- **`core/browser.ensure_url`** (`core/browser.py:834-850`) compares
  `urls.normalize_url` of the two URLs. That function drops the fragment and a
  trailing slash, and keeps the scheme, the authority as written and the query.
  `ensure_url` is its only caller in the package. `ensure_url` has no unit test.
  `Actions._at` (`core/actions.py:1648`) is its only caller.
- **`urls.page_of`** (`urls.py:87`) is origin plus path. Two places use it:
  - `Workspace.pruned` (`workspace/store.py:245-257`), for every history entry
    below the top one;
  - the Control hand-back's `visited` list (`workspaces.py:892`), for every page
    but the last.

  History is keyed by origin (`Workspace.visited`). A reopen goes back to
  `history[0].url`, which is kept whole, fragment included.
- **`places._path_problem`** (`places.py:207`) refuses any `#`, so no flow that
  went through save has one. The new syntax is additive. `PathGlob`
  (`places.py:231`) is a segment matcher with no regex, kept so for the reason
  in its docstring. A route glob can reuse it as it is.
- **`save_flow`'s description** (`flows/api.py:459-461`) already says "a flow
  with neither is never named", and so does `SITES_DESCRIPTION`. Ruling 5 needs
  only the admin UI's line and a test that pins the tool's sentence.
- **The Move to global dialog** is the `moveBody` snippet in
  `ui/src/admin/FlowsPane.svelte:137`. The flow it shows is the whole document
  (`FlowDoc`, `ui/src/lib/types.ts:97`), which carries `sites` and `paths` when
  they are written. The type does not declare them yet.
- **Words that describe the old page:**
  - `FLOWS_HINT_DESCRIPTION` (`core/capabilities.py:167`): "(host, port or path)";
  - `PATHS_DESCRIPTION` (`places.py:32`): "The query and fragment are ignored";
  - `references/FLOWS.md:170,191`;
  - `references/INTERACTION.md:103`: "`/x#top` are one page";
  - the `_touch` docstring;
  - AGENTS.md's "Site data" bullet on history ("origin and path").

  Every generated wiki action page and `tests/golden/openapi.json` quote
  `FLOWS_HINT_DESCRIPTION`. `tools-on.json` and `tools-off.json` quote
  `PATHS_DESCRIPTION`.

## Rulings

1. **A route is a fragment that starts with `/`, or with `!/` for hashbang apps**
   (Dr K, 11-13). Every other fragment (`#section`, `#access_token=…`) stays
   ignored and unrecorded, as it is now. Nothing detects whether a site is an SPA:
   the URL's shape decides.
2. **One definition of a page: host, port, path and route** (Dr K, 11-13).
   `page_key`, `ensure_url` and place matching all use it. A move to a different
   route is a new page, so `flows_here` hints there and `url=` moves between
   routes. A query inside the route (`#/workspace?team-id=…`) is not part of the
   page, just as the real query is not.
3. **`paths`: an entry containing `#` matches path plus route** (Dr K, 11-13),
   for example `/#/auth/*` or `/app/#/settings/**`, with the same `*` and `**`
   as now. An entry without `#` matches any route, so `paths: [/]` still covers
   every screen of a hash-routed app.
4. **History and reopen treat a route like a path** (Dr K, 11-13). The top entry
   keeps its whole URL, as it does now.
5. **Placeless flows are said to be never hinted** (Dr K, 11-13), in
   `save_flow`'s description and in the admin UI's Move to global.
6. **The route helper** (agent's call, approved with the issue).
   - The route is the fragment when it starts with `/` or `!/`, cut at its own
     `?`, without a trailing `/`.
   - The `!` is dropped, so `#!/a` and `#/a` are the same route, and a `#!/`
     pattern matches a `#/` URL and the reverse.
   - `#/` is the root route, `""`. It is not the same as no route.
   - A URL with no route has route `None`.
7. **Save validation names the fix in every refusal** (agent's call, approved;
   ruling 21 of the 11-12 spec's voice).
   - A path entry has at most one `#`.
   - The part after `#` starts with `/` or `!/`.
   - The `**`-inside-a-segment and `//` refusals apply to the route too.
   - A query after the route (`/#/a?b`) is refused like a query on the path.
8. **Matching edge cases** (agent's call, approved).
   - `/#/` matches the root route only.
   - A URL with no route never matches an entry with `#`.
   - An entry without `#` ignores the route entirely (ruling 3).
9. **History trimming** (agent's call, approved). Entries below the top keep
   origin, path and route, and drop the route's query. The route's query can
   carry tokens, just as the real query can (Copilot #51's reason for trimming).
10. **The admin UI line** (agent's call, approved). The Move to global dialog
    adds, only when the flow has neither `sites` nor `paths`: "It has no sites
    or paths, so it is never named in flows_here."
11. **`url=` compares the route's query as it compares the real query** (this
    spec's call, revising the issue's call). The issue's call compared the page
    key plus the real query and ignored the route's query. But Penpot's file id
    lives in the route's query (`#/workspace?team-id=…&file-id=…`). Ignoring it
    would make `extract(url=…file-id=B)`, called while file A is open, quietly
    read file A. That is the very failure this change exists to fix. Ruling 2's
    "just as the real query is not" holds for the page key, which drives hints
    and matching. `ensure_url` already treats the real query as a reason to
    navigate, and now treats the route's query the same way. Cost if wrong: an
    `url=` that differs only in the route's query reloads the app.
12. **What else moving `ensure_url` onto the page key changes** (this spec's
    call, following from ruling 2).
    - `url=https://app.example/`, given while the app is on `/#/dashboard`,
      now navigates: no route is not the dashboard route. The caller named the
      root page. Today it would read the dashboard.
    - The host is compared without case, and a default port written out equals
      none (`https://x:443/` is `https://x/`). Today each of these caused a
      needless reload. Now neither does.
    - Userinfo is still compared, as `normalize_url` compares it today (Dr K,
      plan review, 2026-11-13). A caller who puts basic-auth credentials in
      `url=` to get past a 401 on the page it is already on needs the browser
      to navigate. A URL carrying userinfo is the same page only as another
      URL carrying the same userinfo.
    - For `ensure_url` only, the root route is the page with no route:
      `https://app/#/` and `https://app/` are one page (task review, Task 1).
      Vue Router's and Angular's hash modes rewrite `/` to `/#/` on load, so
      without this, `url=https://app/` on such an app would reload it on every
      call. The page key keeps `""` and `None` apart, so a `/#/` entry in
      `paths` still matches the root route only (ruling 8).
    - A URL with no page key (`about:blank`, anything not http(s)) still
      compares as `normalize_url` has it, so `url="about:blank"` on a blank page
      does not navigate.

    Cost if wrong: one reload more or less, in a case nobody was relying on.
13. **History keeps a route as written** (this spec's call). `page_of` keeps
    `#!/` as `#!/` and keeps a trailing `/`. It cuts only the route's query. A
    URL in History or in a hand-back summary is a URL, and must still open the
    screen it names. Matching drops the `!`, and History does not. Cost if
    wrong: two spellings of one screen show as two rows below the top.
    A route containing `=` is dropped below the top, as an anchor is (final
    review, Task 3 run). AngularJS hashbang apps rewrite an implicit-flow return
    to `#/access_token=…`, which is shaped like a route but is a token. Cost if
    wrong: a screen whose route holds `=` shows below the top as its path only.
14. **Where the code lives** (this spec's call).
    - `urls.route_of(url) -> str | None` is the one definition of rulings 1
      and 6.
    - `urls.page_key` returns `(host, port, path, route)`.
    - `urls.same_page(a, b) -> bool` is `ensure_url`'s comparison (rulings 11
      and 12). `normalize_url` remains its fallback for a URL with no page key.
    - `urls.page_of` keeps the route (rulings 9 and 13).
    - In `flows/places.py`, a path entry becomes a `PathEntry` of two
      `PathGlob`s: the path, and the route or `None` for any route. No regex,
      as before.

    Cost if wrong: a move between modules.

## Overrides

| 11-12 spec | Was | Now |
|---|---|---|
| ruling 10 | the query and fragment are ignored | the query is ignored, and so is a fragment that is not a route. A route is matched after `#` (rulings 1, 3) |
| ruling 18 | a different page is a different host, port or path | a different host, port, path or route (ruling 2) |
| ruling 21 | a path with `?` or `#` is refused | a path may carry one `#` and a route after it. The refusals name the fix (ruling 7) |
| ruling 23 | the path is split on `/` and the fragment is never read | the route is matched as a second path, with the same `*` and `**` (rulings 3, 8) |
| `references/INTERACTION.md` | `url=` compares with the fragment ignored | it compares host, port, path, route, both queries and userinfo (rulings 2, 11, 12) |
| AGENTS.md, *Site data* | below the top, a history URL keeps its origin and path | its origin, path and route (ruling 9) |

Kept from the 11-12 spec: ruling 8 (discovery, never a leash; no shared code
with `secrets`), ruling 11 (a flow with neither axis is never hinted), ruling 22
(a stored flow whose places cannot be read is listed, never hinted).

## Design

### `urls.py`

```python
def route_of(url: str | None) -> str | None: ...
def page_key(url: str | None) -> tuple[str, int, str, str | None] | None: ...
def same_page(a: str, b: str) -> bool: ...
def page_of(url: str) -> str: ...
```

- `route_of` reads `urlsplit(url).fragment`. It answers `None` unless the
  fragment starts with `/` or `!/`. Otherwise it drops a leading `!`, cuts at
  the first `?` and strips trailing `/`. It never raises, and a URL that does
  not parse is `None`.

  | URL ends | route |
  |---|---|
  | (no `#`), `#`, `#top`, `#access_token=x`, `#!`, `#!top` | `None` |
  | `#/`, `#!/`, `#/?x=1` | `""` |
  | `#/auth/login`, `#!/auth/login/`, `#/auth/login?next=/a` | `"/auth/login"` |

- `page_key` gains `route_of(url)` as its fourth member, with the same
  never-raises guarantee.
- `same_page(a, b)`: when both have a page key, they are the same page if the
  keys are equal, the queries (`urlsplit().query`) are equal, the route
  queries are equal, and the userinfo (the netloc before its last `@`, or `""`)
  is equal, with a route of `""` counting as no route. The route query is the text after the route's own `?`, or
  `""`. When either has no page key, the answer is
  `normalize_url(a) == normalize_url(b)`, as it is today.
- `page_of` is `origin_of(url) + path`, plus `"#" + fragment.split("?", 1)[0]`
  when `route_of(url)` is not `None` and that part holds no `=`.

### `core/browser.ensure_url`

`if same_page(driver.current_url, url): return False`, in place of the
`normalize_url` comparison. Its docstring says that a page is host, port, path,
route and both queries.

### `flows/places.py`

```python
@dataclass(frozen=True)
class PathEntry:
    path: PathGlob
    route: PathGlob | None   # None: any route (an entry without #)

    def matches(self, path: str, route: str | None) -> bool: ...
```

- `Places.paths` becomes `tuple[PathEntry, ...] | None`.
- `applies` unpacks four names and asks `entry.matches(path, route)`.
- An entry is split at its `#`. The path part goes through today's `_path`. The
  route part loses a leading `!` and goes through `_path` too, so `/#/` gives a
  route glob with no units, which matches `""` only.
- `matches` is `self.path.matches(path)`, and then `True` when `self.route` is
  `None`, `False` when `route` is `None`, and otherwise
  `self.route.matches(route)`.

**`_path_problem`, in order.** `{p}` is the entry's `repr`. `{fix}` is the
entry with the query cut from its path and from its route.

| Input | Sentence |
|---|---|
| starts with `#` | `paths: {p} must start with /; write /{entry} for a route on the root path` |
| does not start with `/` | `paths: {p} must start with /` (unchanged) |
| more than one `#` | `paths: {p} has more than one #; write one, before the route, as in /#/auth/*` |
| a fragment that is not a route (`/a#top`, `/#`, `/#!top`) | `paths: {p} has a fragment that is not a route; write {path}: only a fragment starting with / or !/ is matched` |
| a `?` in the path or the route | `paths: {p} has a query; write {fix}: a path matches whatever query follows it` |
| `**` inside a segment, of the path or the route | unchanged sentence |
| `//` in the path or the route (after the `!` is dropped) | unchanged sentence |

In the not-a-route row, `{path}` is the path part with its query cut. So
`/login?next=/a#top` is refused once, and told to write `/login`.

`PATHS_DESCRIPTION` becomes:

> The paths this flow applies at: exact, with * for one segment and ** for any
> depth, such as /login or /apps/*/settings. For an app that routes after #, add
> the route: /#/auth/* or /app/#/settings/**; an entry without # matches any
> route. The query is ignored, and so is any fragment that is not a route. Leave
> it out to match any path.

### The hint

`Workspaces._touch` is unchanged in code: it compares `page_key`s, and those now
carry the route. Its docstring says "host, port, path or route".
`FLOWS_HINT_DESCRIPTION`'s parenthesis becomes "(host, port, path or hash
route)".

### History and the hand-back

Both change through `page_of` and nothing else. `Workspace.visited` still keys
by origin, and the top entry is still whole.

### The admin UI

- `FlowDoc` gains `sites?: unknown` and `paths?: unknown`.
- `move()` passes `placeless: doc.sites == null && doc.paths == null` in the
  dialog's data. That is "absent" as `places._declared` reads it.
- `moveBody`'s global branch adds a second paragraph with ruling 10's sentence
  when `placeless` is true.

### Words a model reads

- `references/FLOWS.md`, *Where a flow applies*:
  - the page change that hints is host, port, path or hash route;
  - a path bullet teaches `/#/auth/*`, `/app/#/settings/**` and `#!/`, and says
    that an entry without `#` matches every screen;
  - a Penpot-like example beside the existing one.
- `references/INTERACTION.md`, *Reach the page in one call*: `/x`, `/x/` and
  `/x#top` are one page; `/#/a` and `/#/b` are two; so are `?p=1` and none, in
  the query or in the route.
- `SKILL.md` needs no line. It sends a model to FLOWS.md for writing a flow, and
  its `flows_here` paragraph is about pages, whatever a page is.

## Where it lands

- **Code:** `urls.py`, `core/browser.py`, `flows/places.py`,
  `core/capabilities.py` (`FLOWS_HINT_DESCRIPTION`), and the `_touch` docstring
  in `workspace/workspaces.py`.
- **UI:** `ui/src/lib/types.ts`, `ui/src/admin/FlowsPane.svelte`.
- **Generated:** `tests/golden/openapi.json`, `tools-on.json` and
  `tools-off.json`, and the wiki's generated pages (every action page carries
  `flows_here`'s description, and `save_flow` and the flow schema pages carry
  `PATHS_DESCRIPTION`).
- **The skill:** `references/FLOWS.md`, `references/INTERACTION.md`.
- **AGENTS.md:**
  - *Site data*: a history URL below the top keeps its origin, path and route;
  - *A flow knows where it applies*: one sentence saying a page is host, port,
    path and hash route (`urls.page_key`, `urls.route_of`), and that matching,
    the hint and `ensure_url` (`urls.same_page`) share it.
- **CHANGELOG** `[Unreleased]`: "A flow's `paths` can name a hash route
  (`/#/auth/*`), and `url=` moves between hash routes."

## Tests (for the plan)

- `test_urls.py`:
  - `route_of` over the table above;
  - `page_key` with a route;
  - `page_of` keeping a route without its query, and dropping an anchor and
    `#access_token=`;
  - `same_page` over route, anchor, route query, real query, host case, default
    port, userinfo and `about:blank`;
  - `ensure_url` navigates on a route change and on a route-query change, and not
    on an anchor change.
- `test_places.py`:
  - route patterns, `!/` both ways, `/#/` at the root only;
  - a `#`-less pattern against routed URLs;
  - an anchor and `#access_token=` against a `#` pattern;
  - a route query ignored;
  - every refusal with its sentence.
- `test_workspaces.py`: `_touch` hints on a route change, and not on an anchor
  change or a route-query change.
- `test_history.py`: `pruned` keeps the route without its query, and drops
  `#access_token=`.
- `test_flowapi.py`: `save_flow`'s description says a flow with neither is never
  named.
- `FlowsPane.test.ts`: the move dialog says it for a placeless flow, and does
  not for a placed one.
- No integration flow (AGENTS.md).

## Out of scope

- The other two parts of #134: the late title (`core/recipe.py`), and outline
  in overlay views.
- Capture's own URL trimming (`capture/masking.py`). Ruling 4 is about History
  and reopen, and capture's navigations keep origin and path.
- Detecting SPAs by any means (ruling 1).
- A separate `routes` key (the issue's alternatives).
