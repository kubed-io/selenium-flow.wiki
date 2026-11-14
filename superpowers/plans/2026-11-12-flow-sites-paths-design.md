# Flows know where they apply: sites × paths, hinted when the page changes

> **History.** Shipped in #114. What it asked for now lives in the living spec:
> [saved-flows](../specs/saved-flows.md) (FLOW-19 to FLOW-29). The rulings hold as follows: `sites`
> and `paths` as separate lists, ports, `*.` and `*`/`**`, the matching rules, a missing axis meaning
> any and never a leash (1, 2, 8, 9, 10, 11, 23) in FLOW-19 to FLOW-24; unreadable places listed and
> never hinted (22) in FLOW-24; the strict save refusals (21) in FLOW-24; the hint's entry, its
> ten-entry cap with the workspace first, `global` yielding to a same-named own flow and the cache
> keyed on the library's revision with no time limit (3, 5, 13, 16, 17) in FLOW-25 and FLOW-26; when a
> result hints, `open_session` always, steps never and the run's report once (6, 7, 12, 15, 18, 19,
> 20, 24) in FLOW-27 to FLOW-29; `flows_here` on `workspace://current` (25) in FLOW-28; places in
> listings and on `save_flow` (26) in FLOW-17 and FLOW-41. Ruling 4 (run a hinted flow only when it
> fits the task) and 14 live in the plugin's skill, not the spec.
> **Overtaken:**
> - Rulings 10, 18, 21 and 23 were revised by [hash-routes](2026-11-13-hash-routes-design.md): a page
>   is host, port, path and route, and a path entry may carry one `#route` (FLOW-21 to FLOW-24,
>   FLOW-27).
> - Ruling 5 and 24: the cache is `FlowStore._placed`, keyed on `FlowStore.revision`; there is no
>   `store.version()` and no `FlowStore.catalogue`. The listing's `catalogue` is `flows.api.catalogue`
>   and does not feed the hint.
> - The saga's `flow://here` and `GET /flows?url=` were not built (ruling 25).


**Status: SETTLED 2026-11-12, issue #114.
Rulings 1-8 and 25 are Dr K's, from the issue thread of 11-12. Rulings 9-14 are
the issue's leanings, which Dr K asked to be adopted as rulings. Rulings 15-24
and 26-27 are the agent's calls, which Dr K accepted as written on 11-12. Each
still says what it would cost if it were wrong.** This
spec revises the saga's §F1.33 (a flow declares where it applies), §F1.34
(`flow://here`), §F1.35 (`flows_here` on the status) and plan item E11
(`docs/saga/Chapter_1_The_Flight_Plan.md`). Where they disagree, this spec wins.
*Overrides* lists each disagreement.

## Brief

An agent has no prompt to use a flow. It either remembers that one exists or
reads the whole `flow://flows` library and guesses. With a few dozen flows
across several sites, nearly all of them are noise on any given page, and the
one that fits gets missed.

So a flow says where it applies, as two lists: the **sites** it runs on and
the **paths** it runs at. The same flow runs on `localhost:8080` in development
and on `example.com` live at the same path, and the same form can sit at two
paths, so the flow carries the two lists and not every pair of them. When a call leaves
the browser on a new page, its result names the flows that apply there. The
agent is told at the moment it matters, without having to think to ask.

```yaml
name: login
description: Sign in to the admin panel with an email and password
sites:
- localhost:8080
- example.com
paths:
- /login
- /admin/login
parameters:
  type: object
  properties:
    email: {type: string}
  required: [email]
steps: [...]
```

A result that lands on `http://localhost:8080/login` then carries:

```json
"flows_here": [
  {"name": "login", "uri": "flow://flows/login",
   "description": "Sign in to the admin panel with an email and password",
   "parameters": ["email"], "required": ["email"]}
]
```

## Research that shaped it

Checked against the code on 2026-11-12.

- **None of E11 was built, and no URL matcher exists.** §F2.5 swapped the
  `url` condition Chapter 2 meant to build on E11's matcher for a JavaScript
  `assert`. There is no `fnmatch` anywhere in `kubed/`.
- **`urls.py` has three readings of a URL, and none of them suits this:**
  - `host_of` lowercases the hostname and drops the port;
  - `origin_of` is `scheme://host[:port]` and drops only a default port;
  - `secrets.origin` / `_origin` (secrets.py:72-110) is the leash's own exact
    origin, and keeps any port that is written, even a default one.

  Ruling 2's rule for ports is a fourth reading (the scheme ignored, the port
  checked only when the site names one), so it gets a matcher of its own.
- **The flow document.** `flows/document.py` has `DOCUMENT_KEYS =
  ("description", "parameters", TIMEOUT, "steps")`.
  - The HTTP save picks exactly these keys from its body.
  - The published document schema (`flow://schema`) describes exactly these.
  - A test holds `save_flow`'s MCP signature to the same set.
  - `validate()` collects every problem before refusing, and `concerns()` gives
    save-time warnings.
- **Listing all the flows already costs little.** `flows/store.py`
  `summaries()` reads every flow file through `library.view`, a parse cache
  keyed on the file's text (§F4.19), so a warm listing reads the files but
  never re-parses them. `store.version(workspace)` (store.py ~320) is a token
  built from each file's name, inode, size and mtime. It only stats the files
  and never opens one, and it changes whenever a flow is saved, deleted, moved
  or edited in place.
- **One place already notices that the page changed.** Every record write
  after an action goes through `Workspaces.settle` (workspaces.py:914) and on
  into `touch` (:1291):
  - single calls (`act`, :795), flow runs (`flows/api.py` :686, :702, :747) and
    bound writes (`secrets.py` :797) all reach it;
  - `touch` already hands one-time news back onto the result: a silent
    reopen's report, as `result["site_data"]`, through `store.change`;
  - inside `touch`'s `fn`, the record's `history[0].url` is the page before the
    write. `Workspace.visited` then moves each new page's origin to the top
    (store.py:222);
  - a withheld URL (`url=None`, §F1.24) records nothing.
- **`open_session` writes through `remember`, not `settle`**
  (workspaces.py:1125). It builds its answer itself (:1170-1175), and so does
  `_held` (:1177) for an open that lost a race to bind.
- **Layering.** `flows/` imports `workspace/` (`engine.py`, `api.py`), and
  `workspace/` imports nothing from `flows/`. So `Workspaces` cannot ask the
  flow store directly. The precedent is a function handed in by `server.py`,
  as `sinks=` is.
- **Result shapes.** Each capability's `response` column is written by hand
  (`core/capabilities.py`).
  - `_page()` (:160) builds every page-reporting response from `PAGE_STATE`
    plus the optional `SITE_DATA_HINT` and `PAGE_HINT`.
  - The run report's shape is in `spec/schemas.py` (~418-431) and carries the
    same two hints.
  - A new optional field has to be added there, or the published contract stops
    matching what the results carry.
- **The Control notice is MCP-only** (`mcp/control.py`, ruling 18 of the live
  control spec), because it is prose for a model. It is the precedent for a
  field on every MCP result, not for this one (ruling 7).
- **Resources and the skill.**
  - Flows are read as `flow://flows`, `flow://flows/{name}` and
    `flow://schema`.
  - There is no `list_flows` tool any more, so E11's
    `list_flows(everywhere=)` has nowhere to go.
  - `GET /flows` (`flows/api.py` ~785) is the HTTP listing.
  - Every served URI needs a `show` row (`tests/test_show_inventory.py`).
  - `SKILL.md` and `references/FLOWS.md` never tell an agent to look for a flow
    before driving by hand.

## Rulings

1. **A flow declares `sites` and `paths`, separately** (Dr K, issue #114). A
   flow applies to a URL when the URL's host matches one of `sites` and its path
   matches one of `paths`. This replaces §F1.33's whole-URL `urls:` globs.
2. **Ports: a site written with a port matches only that port, and one written
   without a port matches any port. The scheme is ignored** (Dr K, 11-12). This
   is its own small matcher, and none of the three readings in `urls.py`. The
   test that keeps it apart from the secret leash (§F1.33) stays (ruling 8).
3. **The hint carries enough to decide** (Dr K, 11-12): each flow's URI, its
   description, its parameter names, and which of them are required.
4. **What an agent does with a hint** (Dr K, 11-12):
   - **Run it** (`run_flow`) when the description matches the task it was
     given and it has every required parameter. Reading it first would cost a
     call for nothing, and a failed run already points at the skill.
   - **Read `flow://flows/{name}` first** otherwise: the description is
     unclear, there is a parameter it cannot fill, or the flow writes something
     it was not asked to write.
   - **Never run a flow just because it is hinted.** The hint says "this fits
     the page", not "this is your task".

   This rule is the skill's opening move, and it replaces "list your flows".
5. **The catalogue cache is keyed on `store.version()`, with no TTL** (Dr K,
   11-12). E11's short-TTL cache is dropped.
6. **The hint is decided in `settle` → `touch`, beside the reopen's `site_data`
   news** (Dr K, 11-12). A withheld URL never hints, and that is correct.
   `open_session` records through `remember`, so it hints too (ruling 19).
7. **The hint is a result field on both surfaces** (Dr K, 11-12). The Control
   notice was MCP-only because it is prose for a model. This is data, and the
   admin UI or a script can use it.
8. **Discovery, not a leash** (kept from §F1.33, issue #114). The hint never
   gates a run: a flow's first step is often `navigate`, so the browser is
   elsewhere when it starts. It never hides a flow from `flow://flows`, and it
   stays apart from a secret's origin-exact `_allowed_urls`, with a test that
   keeps the two from being merged.
9. **Site syntax: a host with an optional port, `*.` allowed in front** (issue
   leaning, adopted). For example `localhost:8080`, `example.com`,
   `*.example.com`, `127.0.0.1:3000`, `[::1]:8080`. Hosts compare without case.
10. **Path syntax: exact by default, `*` for one segment, `**` for any depth**
    (issue leaning, adopted), as in `/apps/*/settings` or `/docs/**`. The query
    and fragment are ignored.
11. **A missing axis means any** (issue leaning, adopted). `paths` without
    `sites` applies on every site, and `sites` without `paths` on every path of
    those sites. **A flow with neither is never hinted**, so every flow saved
    before this stays out of the hints until its author says where it applies.
12. **When: the page changed, or a browser was opened** (issue leaning, adopted).
    A result hints when its page is a different page from the one the record
    last held (ruling 18), and `open_session` always hints. Other results do
    not.
13. **The `global` library matches too, and a workspace's own flow wins a name
    clash**, as it does in a listing today (issue leaning, adopted).
14. **The skill teaches it** (issue leaning, adopted). `SKILL.md`'s opening move
    is ruling 4. `references/FLOWS.md` teaches `sites` and `paths` when it
    teaches saving, and says a flow without them is never hinted.
15. **The field is `flows_here`, and it is absent when nothing applies**
    (agent's call). The name is §F1.35's, so the saga's readers recognise it. It
    is absent rather than `[]`, so a result's shape changes only when there is
    something to say, as `site_data` and `page` do. It is a structured field
    only, with no MCP `resource_link` content blocks: Claude Code shows a model
    only the structured content of a result that has some, so a link block
    would be a second copy that is seldom seen. Cost if wrong: adding the
    blocks later is additive.
16. **Each entry is `{name, uri, description, parameters, required}`** (agent's
    call, on top of ruling 3).
    - `name` is what `run_flow` takes, so the agent does not have to parse it
      out of the URI.
    - `parameters` and `required` are lists of names, from `Shape.declared` and
      `Shape.required`. They are never the parameter schema: that is the
      flow's, one read away.
    - A flow from `global` also carries `"shared": true`, the flag a listing
      already uses.

    Cost if wrong: a field renamed.
17. **At most 10 entries: the workspace's own flows before `global`'s, each by
    name** (agent's call). A hint is a pointer, not a listing, and a page that
    many flows claim is already noise. Cost if wrong: a page with 11 matching
    flows hides one. That is unlikely with the rule in ruling 11, and the
    listing still has it.
18. **"A different page" means a different host, port or path** (agent's call).
    Those are exactly what matching reads, so a change in the query, the
    fragment or the scheme cannot change which flows apply, and it does not
    hint.
    - The page before is the record's `history[0].url`, read inside `touch`'s
      `fn` before `visited`.
    - The page after is the last page with an origin among the ones the write
      records (a run passes several).
    - A change of page hints even when the same flows apply on both pages: the
      rule stays one comparison, and an agent that has moved on is reminded.

    Cost if wrong: a flow re-hinted page after page across a site its `paths`
    cover. If that turns out to be noise, the fix is to compare the matched
    sets, which is a local change.
19. **`open_session` hints for the page it opened on, every time** (agent's
    call). A new browser is a new start for the agent, even when it reopens the
    very page the record held. `_held`, the answer for an open that lost a race
    to bind, hints for the record's page the same way. A silent reopen after a
    reap (`resolve`, :585) does not hint by itself: the call that caused it does
    if its page differs from the record's. Cost if wrong: one hint more or less.
20. **Inside a run, steps do not hint; the run's report does** (agent's call).
    Steps settle with `touch=False` and carry no hint. The report's final
    `settle` (`flows/api.py` :747) compares the run's last page with the record
    from before the run, so an agent learns what fits where the run ended. The
    flow that just ran is not left out. Cost if wrong: a filter.
21. **Save validates strictly, and refuses each problem with the fix** (agent's
    call; validation happens when a flow is saved, document.py's own rule).
    - `sites` and `paths`, when given, are non-empty lists of strings.
      `sites: []` is refused with "leave it out to match any site", and the
      same for paths.
    - A site is a host with an optional port and an optional `*.` in front.
      Refused, each naming what to write instead: a scheme (`https://`), a path,
      a query, userinfo, a bare `*` ("leave sites out to match any site"), a
      `*` anywhere but the front, and a port that is not a number from 1 to
      65535.
    - A path starts with `/`. Refused: a query or fragment, `**` inside a
      segment (`/a**b`), and an empty segment (`//`).
    - A duplicate entry is harmless and is kept.

    Cost if wrong: an author has to write a site the strict way.
22. **A stored flow whose `sites` or `paths` cannot be read is never hinted,
    and is still listed and runnable** (agent's call). A hand-edited file never
    passed through save. Failing open (§F1.33) means it is never hidden or
    refused; it does not mean it is hinted on every page, which would be noise.
    Its reason is logged once per version, never with the values.
23. **Matching rules in full** (agent's call, on top of rulings 2, 9 and 10).
    - **The host.** A URL's host is `urlsplit(url).hostname`, lowercased. An
      IPv6 site is written in brackets, and matched without them.
      `*.example.com` matches any depth of subdomain (`a.example.com`,
      `a.b.example.com`) but not `example.com` itself, so a flow for both lists
      both.
    - **The port** is the URL's explicit port or its scheme's default. A site
      with a port matches only that port, so `example.com:443` matches
      `https://example.com/`.
    - **The path** is split on `/`. A URL with an empty path reads as `/`, and a
      trailing slash is ignored on both sides, as `urls.normalize_url` ignores
      it.
      - A segment of the pattern matches one segment of the path; `*` within it
        matches any characters in that segment (`/report-*`).
      - `**` as a whole segment matches zero or more segments, so `/docs/**`
        matches `/docs` and `/docs/a/b`.
      - Paths compare with case, as HTTP paths do. Percent-encoding is compared
        as the browser reports it.
    - **No match** for a URL without an http(s) scheme (`about:blank`,
      `data:`), so a cleared page never hints.

    Cost if wrong: a pattern matching a little more or less than its author
    meant.
24. **Where the code lives** (agent's call).
    - **The matcher** is a new pure module, `flows/places.py`: it parses
      `sites` and `paths` and answers `applies(places, url) -> bool`. It
      imports no `secrets`, and `secrets` imports nothing from it.
    - **The catalogue** is `FlowStore.catalogue(workspace)`: the merged
      summaries of the workspace's flows and `global`'s, each with its parsed
      places, cached per workspace under the pair of `version()` tokens (own and
      `global`) in a small LRU in process memory (ruling 5). A hit costs a stat
      of each flow file and no read. `flows_here(workspace, url)` filters it and
      shapes the entries (rulings 16 and 17).
    - **The wiring.** `Workspaces` takes `hints: Callable[[str, str],
      list[dict]] | None`, handed in by `server.py` (as `sinks=` is), so
      `workspace/` still imports nothing from `flows/`.
    - **The flow.** `touch`'s note says whether the page changed and which page
      it is now, and `settle` calls `hints` *outside* the store's `fn` (slow
      work stays out of `fn`, AGENTS.md) and puts a non-empty answer on
      `result["flows_here"]`. A failure in `hints` is logged by type and leaves
      the result alone: a hint is never a reason to fail a call.

    Cost if wrong: a move between modules.
25. **The pull side: `flows_here` on `workspace://current`, and nothing more**
    (Dr K, 11-12, the issue's item 6).
    - **Ship** `flows_here` on `workspace://current` and `GET /browser`, for the
      record's `url` and from the same catalogue. It is §F1.35 at no new cost,
      and it is what an agent that skimmed past a hint can reread. It reads the
      record, never the Grid, so a page that navigated by itself since the last
      call is not reflected (§F1.34's own trade).
    - **Not shipped:** `flow://here` and E11's `GET /flows?url=`. Both are noted
      as possible later additions (see *Later*). Dr K: nothing asks for a
      browserless "what fits this URL" today. The admin UI shows a workspace's
      live browser, and a script has one.
26. **Listings show where a flow applies** (agent's call). `library.summary`
    gains `sites` and `paths` when the document has them, so `flow://flows`,
    `GET /flows` and the admin's flow list show them with no further work.
    `save_flow` gains `sites: list[str] | None` and `paths: list[str] | None`,
    and its docstrings say, for the model, what each one matches and that a flow
    without either is never hinted. Cost if wrong: two fields in a listing.
27. **What is not built** (agent's call):
    - the saga's open question #14, a warning when a flow's places miss the
      current page and its first step does not navigate. `concerns()` already
      warns about a first step that does not navigate.
    - any change to the session bus: events stay value-free, and a hint is never
      an event.

## Overrides

| Saga | Was | Now |
|---|---|---|
| §F1.33 | `urls:` globs over the whole URL, with `fnmatch` | `sites` and `paths`, each matched on its own (rulings 1, 2, 9, 10, 23) |
| §F1.33 | absent `urls` means everywhere | neither axis means never hinted; one axis absent means any on that axis (ruling 11) |
| §F1.33 | a path-less URL reads as ending in `/` | kept, as an empty path reading as `/` (ruling 23) |
| §F1.34 | `flow://here` and `list_flows(everywhere=False)` | neither; there is no `list_flows` tool, and the hint and `workspace://current` cover the pull (ruling 25) |
| §F1.35 | `flows_here`: names only, on the status | `flows_here` on every result that changes page and on the status, each entry with its description and parameters (rulings 3, 15, 16, 25) |
| §F1.35, E11 | a short-TTL catalogue cache | keyed on `store.version()`, no TTL (ruling 5) |
| E11 | `/flows/list` takes `url=` | not built (ruling 25) |

Kept as §F1.33 has it: discovery, never a leash; no gate on a run; apart from
`_allowed_urls` (ruling 8).

## Design

### The document

`DOCUMENT_KEYS` becomes `("description", "sites", "paths", "parameters",
TIMEOUT, "steps")`.
- `validate()` gains `places.problems(document)` (ruling 21), collected with
  every other problem.
- The HTTP save, the `flow://schema` document schema and the generated wiki
  page follow `DOCUMENT_KEYS`.
- The MCP `save_flow` signature gains the two arguments (ruling 26), and the
  test that holds it to `DOCUMENT_KEYS` keeps it there.
- `dump()` writes keys in the order given, so a saved flow reads `name,
  description, sites, paths, parameters, ...` as the example above does.

### The matcher (`flows/places.py`)

Plain Python and `urllib.parse`, and listed in `test_boundaries` among the
plain modules (no `selenium`).
- `Places.parse(document) -> Places | None`: `None` when the document declares
  neither axis.
- `problems(document) -> list[str]`: save's sentences (ruling 21).
- `Places.applies(url) -> bool` (ruling 23).
- `page_key(url) -> tuple | None`: `(host, port, path)`, for ruling 18's
  comparison. It belongs to the matcher because it is "what matching reads".
  `None` when the URL has no http(s) origin.

### The catalogue and the hint

- `FlowStore.catalogue(workspace)` and `flows_here(workspace, url)` as in
  ruling 24.
- The workspace's own flows win a name clash (ruling 13), and entries come in
  ruling 17's order.
- A store with no data directory, or a workspace with no flows, answers `[]`.

### Where the hint is added

| Call | Through | Hints when |
|---|---|---|
| any action (`act`) | `settle` → `touch` | its page differs from the record's (ruling 18) |
| a bound write | `settle(url=safe)` | `safe` is a page, and it differs; a withheld URL never hints (ruling 6) |
| a flow run | the report's final `settle(url=visited)` | the run's last page differs from the record from before the run; steps never hint (ruling 20) |
| a hand-back (`settle(url=None)`) | — | never |
| `open_session`, `_held` | their own answers, after `remember` | always, for the page opened on (ruling 19) |
| `workspace://current`, `GET /browser` | `describe` | always, for the record's `url` (ruling 25) |

Both surfaces return the result dict, so the field reaches MCP (as structured
content) and HTTP alike with no surface code (ruling 7).

### The published shapes

- `core/capabilities.py` gains `FLOWS_HINT`, beside `SITE_DATA_HINT`, with each
  entry's fields described for a reader choosing a flow, and kept out of
  `required`.
- `_page()` adds it, so every page-reporting response publishes it.
- So do `open_session`'s response, the run report in `spec/schemas.py`, and the
  `workspace://current` schema.
- `Flow` and `FlowSummary` in `spec/schemas.py` gain `sites` and `paths`
  (arrays of strings, optional), described as ruling 23 matches them.
- `tests/golden/openapi.json` is regenerated.

### Examples

These are what the builder should produce, for the flow in the brief, saved in
workspace `acme` and visited on `http://localhost:8080/login?next=/admin`.

**The flow as it is read** (`flow://flows/login`, `GET /flows/login`). The two
new keys sit after `description`, in `DOCUMENT_KEYS` order:

```json
{
  "name": "login",
  "workspace": "acme",
  "shared": false,
  "description": "Sign in to the admin panel with an email and password",
  "sites": ["localhost:8080", "example.com"],
  "paths": ["/login", "/admin/login"],
  "parameters": {
    "type": "object",
    "properties": {
      "email": {"type": "string"},
      "remember": {"type": "boolean"}
    },
    "required": ["email"]
  },
  "timeout": 60,
  "steps": [
    {"tool": "write", "args": {"selector": {"css": "input[name=email]"}, "text": "${email}"}},
    {"tool": "write", "args": {"selector": {"css": "input[name=password]"},
                               "secret": {"name": "acme-admin", "key": "password"}}},
    {"tool": "interact", "args": {"selector": {"css": "button[type=submit]"}}}
  ]
}
```

**Its entry in a listing** (`flow://flows`, `GET /flows`). `sites` and
`paths` appear only when the document has them (ruling 26):

```json
{
  "name": "login",
  "workspace": "acme",
  "description": "Sign in to the admin panel with an email and password",
  "sites": ["localhost:8080", "example.com"],
  "paths": ["/login", "/admin/login"],
  "parameters": {"type": "object", "properties": {"email": {"type": "string"},
                 "remember": {"type": "boolean"}}, "required": ["email"]},
  "step_count": 3,
  "shared": false
}
```

**A result that lands there** (`navigate`, `POST /browser/navigate`). The
shared library's `cookie-banner` (`paths: ["/**"]`, no `sites`) also applies,
so it follows the workspace's own flow (ruling 17) and carries `shared`
(ruling 16):

```json
{
  "url": "http://localhost:8080/login?next=/admin",
  "title": "Sign in",
  "flows_here": [
    {
      "name": "login",
      "uri": "flow://flows/login",
      "description": "Sign in to the admin panel with an email and password",
      "parameters": ["email", "remember"],
      "required": ["email"]
    },
    {
      "name": "cookie-banner",
      "uri": "flow://flows/cookie-banner",
      "description": "Dismiss the cookie consent banner",
      "parameters": [],
      "required": [],
      "shared": true
    }
  ]
}
```

The same `flows_here` appears on `workspace://current` and `GET /browser`
while the record's page is this one (ruling 25). A later
`navigate` to `http://localhost:8080/login?next=/billing` carries no
`flows_here`, because only the query changed (ruling 18). One to
`https://example.com/admin/login` carries it again.

### Words a model reads

- **`SKILL.md`.** The opening move is ruling 4, said as a short rule: if a
  result names `flows_here`, run the one that is your task when you have its
  required parameters, read it first when you are not sure, and never run one
  because it is there.
- **`references/FLOWS.md`.**
  - Saving teaches `sites` and `paths`, with the two-environment example.
  - It says a flow without them is never hinted.
  - It says they are never a security boundary (ruling 8).
- **`save_flow`'s docstrings** for the two new arguments (ruling 26).
- **The `flow://schema` description** for the two keys.

## Where it lands

- **Code:**
  - `flows/places.py` (new), `flows/document.py`, `flows/library.py`
    (`summary`), `flows/store.py` (`catalogue`, `flows_here`);
  - `workspace/workspaces.py` (`hints=`, `touch`'s note, `settle`, `open`,
    `_held`, `describe`), `server.py` (wiring);
  - `mcp/tools.py` (`save_flow`), `flows/api.py` (the HTTP save picks the keys
    already);
  - `core/capabilities.py`, `spec/schemas.py`.
- **Generated:** the golden OpenAPI file, and the wiki's `save_flow` page and
  flow schema page via `python scripts/generate_wiki.py`.
- **The skill:** `skills/selenium-flow/SKILL.md`, `references/FLOWS.md`.
- **README.md**, where it describes flows.
- **AGENTS.md:** a short section, "A flow knows where it applies", stating:
  - rulings 8 and 11;
  - that the hint is decided in `settle` and handed in as `hints=`;
  - that the cache key is `version()`;
  - that `places.py` and the secret leash never share code, and which test says
    so.
- **CHANGELOG** `[Unreleased]`, one line: "A flow can declare the `sites` and
  `paths` it applies to, and a result that lands on one of them names it in
  `flows_here`."

## Tests (for the plan)

- `test_places.py`:
  - a site with and without a port, against URLs with an explicit, a default
    and another port;
  - the scheme ignored, `*.example.com` against a subdomain, a deeper one and
    the apex;
  - an IPv6 site;
  - exact paths, a trailing slash, an empty path, `*` across a whole segment and
    inside one, `**` at zero and at several segments;
  - the query and fragment ignored;
  - `about:blank` never matching;
  - each axis absent, both absent.
- `test_places.py`, kept apart (ruling 8):
  - `example.com` matches `https://example.com:8443/x` for a flow, while
    `secrets.origin` treats the two as different origins;
  - `places.py` does not import `secrets`, and `secrets` does not import
    `places`.
- `test_flow_document.py`: each refusal in ruling 21 with its sentence; a valid
  document round-trips through save with its keys in order; `DOCUMENT_KEYS`
  and `save_flow`'s signature still agree.
- The catalogue:
  - a hit makes no file read, and a save, a delete, an in-place edit and a
    `global` change each make the next call miss;
  - own beats `global`, and the order and cap of ruling 17 hold;
  - a stored flow with unreadable places is listed and not hinted (ruling 22).
- `test_workspaces.py`, the hint:
  - a page change hints, and a query-only change does not;
  - a withheld URL never hints;
  - a run hints from its last page and its steps do not;
  - `open_session` and `_held` hint;
  - `hints` raising leaves the result as it was;
  - the field is absent when nothing applies.
- `test_surfaces.py` / `test_openapi.py`: `flows_here` is published on every
  `_page()` response, on `open_session`, on the run report and on
  `workspace://current`.
- `test_wiki.py` and the golden file pass against regenerated output.
- No integration flow (AGENTS.md): nothing a person would see break escapes a
  unit test.

## Later

Possible additions, not built here (ruling 25). Each one adds to what this spec
builds and changes none of it:

- **`flow://here`**: the flows that apply to the record's page, as a resource.
  It needs a `show` row and view, and must not collide with
  `flow://flows/{name}` (§F1.34).
- **`GET /flows?url=`**: what applies to a given URL, for a caller with no
  browser (E11).

## Out of scope

- The explorer agent in the plugin issue that follows, which leans on these
  hints.
- The saga's open question #14 (ruling 27).
- Showing `sites` and `paths` as anything but YAML in the admin flow editor.
- Any change to the secret leash.
