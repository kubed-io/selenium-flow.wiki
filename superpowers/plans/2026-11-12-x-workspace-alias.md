# Request headers: `X-Workspace` is an alias of `Sf-Workspace`: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `X-Workspace` names the workspace again, as the one alias of `Sf-Workspace`, so a Claude.ai connector (whose static headers must be on Anthropic's allowlist, where `sf-workspace` is not) can name its workspace. `Sf-Workspace` wins when both are sent. The other six old `X-` names stay refused.

**Architecture:** One constant, `WORKSPACE_ALIAS`, beside `WORKSPACE_HEADER`. `Caller.from_request` reads it only when `Sf-Workspace` gives nothing, so every existing rule (`BOTH`, `_two_names`, `named_by`) applies to it unchanged. `X-Workspace` leaves `OLD_HEADERS`. A task's worker drops a saved alias as it drops a saved `Sf-Workspace`. Everything else is words: the OpenAPI description, README, AGENTS.md, the wiki and the skill.

**Tech Stack:** Python 3.11+, FastMCP 4, Starlette, pytest. No `ui/` change.

**Spec:** `docs/superpowers/specs/2026-11-12-x-workspace-alias-design.md`, settled on #103: rulings 1–10 stand, and ruling 11 (the changelog's wording) is Dr K's, from #120 on 11-13. This plan adds none. The spec is the design. It was finished this round, not replaced. Checked against the code on 11-12, three of its details were corrected in it: Dr K's fixture names (`drk`, `desk`), the generated wiki pages (they do not carry the header's description, so regenerating changes nothing), and `TROUBLESHOOTING.md` (it never says `X-Workspace` is refused, so it is not edited). It also gained two stale sentences in tests: the docstring at `tests/test_routes.py:767-769` and the comment at `tests/test_openapi.py:67`.

## Design

The spec's *Design* section is what this builds. The one line of code that decides the behaviour, in `from_request` (`workspace/workspaces.py:208`):

```python
header = _names(headers.get(WORKSPACE_HEADER)) or _names(headers.get(WORKSPACE_ALIAS))
```

What follows from it, and from nothing else:

| Request | Outcome |
|---|---|
| `x-workspace: desk` | names `desk`, `named_by: header` |
| `sf-workspace: drk`, `x-workspace: desk` | names `drk` (ruling 2) |
| `sf-workspace: drk`, `x-workspace: desk, other` | names `drk`: the alias is not read |
| `sf-workspace: a, b`, `x-workspace: desk` | `_two_names` on `a, b`: `Sf-Workspace` wins, its refusal too |
| `x-workspace: a, b` | `_two_names` (ruling 3) |
| `x-workspace: desk`, `?workspace=desk` | `BOTH` (ruling 3) |
| `x-workspace: "  "` | `UNNAMED` |
| `x-workspace: desk`, `x-browser: chrome` | refused, naming `X-Browser` alone |

The words this plan fixes, where the spec gave the content but not the sentence:

- **`WORKSPACE_ALIAS`'s comment** (`workspaces.py`, under `WORKSPACE_HEADER`): *The one alias (spec 2026-11-12-x-workspace-alias, ruling 5): Claude.ai's connectors can send only allowlisted header names, and `x-workspace` is one where `sf-workspace` is not. Read only when `Sf-Workspace` gives nothing, so the canonical name wins.*
- **`OLD_HEADERS`'s comment** gains: *`X-Workspace` is not among them: it is `Sf-Workspace`'s alias.*
- **The module docstring** (`:11-20`). Item 1 ends with the AGENTS.md gateway sentence below, and the paragraph after the list reads: *``X-Workspace`` is accepted as an alias of ``Sf-Workspace``, for a client such as a Claude.ai connector that can only send allowlisted header names, and ``Sf-Workspace`` wins when both are sent (spec 2026-11-12-x-workspace-alias). The other old ``X-`` headers are refused with the new spelling rather than ignored (spec 2026-10-29-sf-headers, ruling 2).*
- **The worker comment** (`mcp/clients.py:73-75`): *…and by nothing else: never by an Sf-Workspace or X-Workspace the snapshot kept, and never the stdio constant (§F2.12). Without it the worker is unnamed.*
- **The gateway sentence**, word for word in AGENTS.md, the module docstring and the wiki's `Deployment.md`: *Behind agentgateway, the gateway sets `Sf-Workspace`, from `?workspace=`, the caller's `Sf-Workspace`, its `X-Workspace` or the token's user, and drops the query string. A caller's other old `X-` headers cross and are refused.*
- **The shared-header warning** (ruling 10), word for word wherever the docs give a connector row or mention the alias: *A connector's header is the same for every member of the organisation, so they all share one workspace and one browser.*

## Global Constraints

- Python 3.11 is the floor: nothing 3.12+.
- One alias, `X-Workspace`, and no other (ruling 5). The six other old names stay in `OLD_HEADERS`; `x-workspace-id` is not read.
- `Sf-Workspace` stays the name every example and every model-facing text uses. `UNNAMED`, `BOTH` and the handshake instructions in `mcp/tools.py` do not change (ruling 8).
- No second OpenAPI header parameter (ruling 7).
- New and changed tests use `drk` and `desk` as names, never a real person's (Dr K, 11-12). Existing tests that use `kelly` are left as they are unless this plan changes them.
- Earlier specs and plans, `docs/saga/`, and the shipped CHANGELOG sections are history and are not edited.
- Every published shape that moves is a golden: regenerate it with `GOLDEN_UPDATE=1 pytest tests/test_golden.py`, read the diff, and commit it on its own (`CONTRIBUTING.md`).
- The wiki is the `docs/` submodule: a hand-written page changes as a commit inside it, then the pointer here. `python scripts/generate_wiki.py` is run and `tests/test_wiki.py` passes.
- No new integration flow (AGENTS.md: less is more). `tests/integration/` does not change.
- Never commit `openapi.yaml` or `kubed/selenium_flow/http/static/`. Never edit `.github/`.
- The checks, as CI runs them:
  - Python (`test.yml`): `ruff check .` and `pytest`. The integration tests need a Grid and run in CI.
  - OpenAPI (`lint.yml`): `python scripts/generate_openapi.py` succeeds.
  - Changelog (`pr.yml`): a new line under `## [Unreleased]`.

## Review Focus

1. **The gateway's `sf-workspace: drk` beside a connector's `x-workspace: desk`.** Until kubed-io/selenium reads `x-workspace`, this is every Claude.ai connector request behind the gateway. A person expects the call to run in `drk`, not a 400. Task 1 inverts the old test to pin it.
2. **`X-WORKSPACE: desk` in any case, over HTTP.** A person expects it to name `desk` with a 200, as `SF-WORKSPACE` does. Task 1 moves the HTTP refusal rows into a naming test.
3. **An MCP client wired with `X-Workspace` only.** A person expects the first tool call to work in that workspace, not the refusal it got before. Task 1 inverts the MCP-transport test.
4. **A Claude.ai connector calling a task-capable tool (`await_control`) with only `X-Workspace`.** A person expects the task to run in that workspace: named at submission, carried to the worker. Task 2 tests it end to end.
5. **`X-Workspace` beside a still-refused old name (`X-Browser`).** A person expects one refusal naming `X-Browser` alone, never "`X-Workspace` is now `Sf-Workspace`". Task 1 tests it as a unit and over HTTP.

---

### Task 1: `X-Workspace` names the workspace

**Files:**
- Modify: `kubed/selenium_flow/workspace/workspaces.py`: the module docstring (11–20), a new `WORKSPACE_ALIAS` under `WORKSPACE_HEADER` (112), `OLD_HEADERS` and its comment (114–127), `from_request` (208)
- Test: `tests/test_workspaces.py` (74–99, 1528–1561), `tests/test_await_control.py` (445–450), `tests/test_routes.py` (767–769)

**Interfaces:**
- Produces: `WORKSPACE_ALIAS == "x-workspace"`, importable from `kubed.selenium_flow.workspace.workspaces`. `OLD_HEADERS` has six rows, from `"X-Browser"` on, in the same order. `Caller.from_request`'s signature does not change.

- [ ] **Step 1: Write the failing tests.** In `tests/test_workspaces.py`, import `BOTH` and `WORKSPACE_ALIAS` beside `OLD_HEADERS`.

The parametrised `test_each_old_header_is_refused_naming_its_new_one_even_beside_it` (74) follows the table, so it drops `X-Workspace` on its own. Add beside it:

```python
def test_x_workspace_is_not_an_old_header():  # ruling 1
    assert WORKSPACE_ALIAS == "x-workspace"
    assert "X-Workspace" not in OLD_HEADERS
    assert list(OLD_HEADERS) == ["X-Browser", "X-Version", "X-Window-Width", "X-Window-Height",
                                 "X-Page-Load-Timeout", "X-Script-Timeout"]
```

`test_several_old_headers_are_one_refusal_in_the_tables_order` (83) keeps its headers, `x-workspace: desk` included, and expects only the last two lines of its refusal:

```python
    assert str(exc.value) == (
        "`X-Browser` is now `Sf-Browser`: rename the header; "
        "`X-Script-Timeout` is now `Sf-Script-Timeout`: rename the header")
```

`test_the_gateways_name_beside_a_callers_old_header_is_refused` (97) becomes, and Review Focus 1 is it:

```python
def test_the_gateways_name_beats_a_callers_x_workspace():  # ruling 2, Review Focus 1
    caller = caller_of(headers={"sf-workspace": "drk", "x-workspace": "desk"})
    assert (caller.name, caller.named_by) == ("drk", "header")
```

New, after it:

```python
def test_x_workspace_alone_names_the_workspace():  # rulings 1, 6
    caller = caller_of(headers={"x-workspace": "desk"})
    assert (caller.name, caller.named_by) == ("desk", "header")

def test_x_workspace_and_a_query_name_is_both():  # ruling 3
    with pytest.raises(ValueError) as exc:
        caller_of({"workspace": "desk"}, {"x-workspace": "desk"}).name  # noqa: B018
    assert str(exc.value) == BOTH

def test_x_workspace_given_twice_is_two_names():  # ruling 3
    caller = Caller.from_request({}, {"x-workspace": ["desk", "drk"]})
    with pytest.raises(ValueError, match="the request names two workspaces: desk, drk"):
        caller.name  # noqa: B018

def test_sf_workspace_wins_over_an_x_workspace_given_twice():  # ruling 2
    caller = Caller.from_request({}, {"sf-workspace": ["drk"], "x-workspace": ["desk", "other"]})
    assert caller.name == "drk"

def test_sf_workspace_given_twice_is_refused_whatever_x_workspace_says():  # ruling 2
    caller = Caller.from_request({}, {"sf-workspace": ["drk", "desk"], "x-workspace": ["desk"]})
    with pytest.raises(ValueError, match="the request names two workspaces: drk, desk"):
        caller.name  # noqa: B018

def test_a_blank_x_workspace_is_no_name():
    with pytest.raises(ValueError) as exc:
        caller_of(headers={"x-workspace": "  "}).name  # noqa: B018
    assert str(exc.value) == UNNAMED

def test_x_workspace_beside_an_old_header_hears_only_that_one():  # Review Focus 5
    with pytest.raises(ValueError) as exc:
        caller_of(headers={"x-workspace": "desk", "x-browser": "chrome"}).name  # noqa: B018
    assert str(exc.value) == "`X-Browser` is now `Sf-Browser`: rename the header"
```

Over HTTP (1528–1561): delete `XW`. `test_an_old_name_is_a_400_over_http` keeps one row, `("/browser", {"X-Workspace": "desk", "X-Browser": "chrome"}, "`X-Browser` is now `Sf-Browser`: rename the header")`, in place of its two `X-Workspace` rows, beside the `Sf-Workspace` + `X-Browser` row that stays. `test_a_new_header_in_any_case_names_the_workspace_over_http` is parametrised over `"SF-WORKSPACE"`, `"X-Workspace"` and `"X-WORKSPACE"` (Review Focus 2), each answering 200 with `body["workspace"] == "desk"`.

In `tests/test_await_control.py`, `test_an_old_header_lists_tools_and_refuses_the_first_call` (445) becomes, and Review Focus 3 is it:

```python
async def test_x_workspace_names_the_workspace_over_mcp(server):
    hand_back(await hold(server, who="drk"))
    async with over_http(server, "http://test/mcp", headers={"X-Workspace": "w1"}, mode="legacy") as client:
        assert await client.list_tools()
        result = await client.call_tool("await_control")
    assert result.structured_content["handed_back"] is True
    assert result.structured_content["control"]["who"] == ["drk"]
```

In `tests/test_routes.py`, the docstring of `test_sf_workspace_names_the_workspace_over_http` (767–769) reads: *What an operator pins inside a credential, and what the gateway sets from `?workspace=`, the caller's `Sf-Workspace`, its `X-Workspace` or the token's user. A Claude.ai connector sends `X-Workspace`, its alias.* The test does not change.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_workspaces.py tests/test_await_control.py -v`
Expected: FAIL. `WORKSPACE_ALIAS` cannot be imported, and `x-workspace` is still a refusal.

- [ ] **Step 3: Implement** `WORKSPACE_ALIAS`, the line in `from_request` and the `OLD_HEADERS` row's removal, as *Design* has them, with *Design*'s comments and module docstring. `_old_headers` and the rest of `from_request` do not change.

- [ ] **Step 4: Run the suite**

Run: `pytest && ruff check .`
Expected: PASS. Then `grep -rn "is now .Sf-Workspace" kubed tests` finds nothing.

- [ ] **Step 5: Commit** `feat: X-Workspace names the workspace again, as Sf-Workspace's alias`.

---

### Task 2: A task's worker ignores a saved `X-Workspace` (ruling 9)

**Files:**
- Modify: `kubed/selenium_flow/mcp/clients.py`: the import (28), the comment and the pops in `request_values()` (73–80)
- Test: `tests/test_workspaces.py` (`test_off_the_request_object_only_the_carried_name_names_a_caller`, 1594), `tests/test_await_control.py`

**Interfaces:**
- Consumes: `WORKSPACE_ALIAS` (Task 1).

- [ ] **Step 1: Write the failing tests.** In `test_off_the_request_object_only_the_carried_name_names_a_caller`, after its last snapshot and before the `snapshot({})` case, add:

```python
    # An X-Workspace the snapshot kept names nothing either (ruling 9).
    monkeypatch.setattr(
        dependencies, "get_http_headers", snapshot({"host": "test", "X-Workspace": "desk"})
    )
    assert clients_module.request_values() == ({}, {"host": ["test"]})
    with pytest.raises(ValueError, match="name your workspace"):
        _ = clients_module.caller().name

    monkeypatch.setattr(
        dependencies,
        "get_http_headers",
        snapshot({"host": "test", "X-Workspace": "other", clients_module.CARRIED: "desk"}),
    )
    assert clients_module.request_values() == ({}, {"host": ["test"], "sf-workspace": ["desk"]})
```

The docstring's "never an Sf-Workspace the snapshot kept" becomes "never an Sf-Workspace or X-Workspace the snapshot kept".

In `tests/test_await_control.py`, after `test_the_workspace_reaches_the_worker_from_the_query` (Review Focus 4):

```python
async def test_x_workspace_reaches_the_worker(server):
    """Named at submission and carried, as Sf-Workspace is (ruling 9)."""
    hand_back(await hold(server, who="drk"))
    async with over_http(server, "http://test/mcp", headers={"X-Workspace": "w1"}) as client:
        task = await call_tool_task(client, "await_control")
        result = await task.result()
    assert result.structured_content["handed_back"] is True
    assert result.structured_content["control"]["who"] == ["drk"]
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_workspaces.py::test_off_the_request_object_only_the_carried_name_names_a_caller tests/test_await_control.py::test_x_workspace_reaches_the_worker -v`
Expected: the first FAILs, `x-workspace` still in the snapshot's values and naming `desk`. The second passes already, since `Carry` reads the alias at submission; it pins that end to end.

- [ ] **Step 3: Implement.** Import `WORKSPACE_ALIAS` beside `WORKSPACE_HEADER`. In the worker branch, `values.pop(WORKSPACE_ALIAS, None)` beside `values.pop(WORKSPACE_HEADER, None)`. The comment is *Design*'s. `Carry` does not change.

- [ ] **Step 4: Run the suite**

Run: `pytest && ruff check .`
Expected: PASS.

- [ ] **Step 5: Commit** `fix: a task's worker is named only by what was carried, never a saved X-Workspace`.

---

### Task 3: What a generated client reads (ruling 7)

**Files:**
- Modify: `kubed/selenium_flow/spec/schemas.py`: the `Sf-Workspace` description (208–213)
- Modify: `tests/test_openapi.py`: the comment at 67
- Regenerate: `tests/golden/openapi.json`

**Interfaces:** none produced.

- [ ] **Step 1: Change the description.** Keep its first three sentences. The last, "Its old name, X-Workspace, is refused with a 400.", becomes the spec's, word for word: "X-Workspace is accepted as an alias, for clients that can only send allowlisted header names (Claude.ai connectors); when both are sent, Sf-Workspace wins."

- [ ] **Step 2: Fix the stale comment.** `tests/test_openapi.py:67` reads: *Its alias is described in Sf-Workspace's entry, never published as a second parameter (spec 2026-11-12-x-workspace-alias, ruling 7).* The assertion at 68 does not change.

- [ ] **Step 3: See the golden fail**

Run: `pytest tests/test_golden.py -v`
Expected: FAIL, naming the header's description in `openapi.json`.

- [ ] **Step 4: Regenerate and read the diff**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py && git diff --stat tests/golden`
Expected: only `tests/golden/openapi.json` changes, and every changed line is that description, once per occurrence (35 today).

- [ ] **Step 5: Run every check**

Run: `python scripts/generate_wiki.py && git -C docs status --porcelain && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS. `git -C docs status --porcelain` prints nothing: no generated page carries the header's description.

- [ ] **Step 6: Commit** the code and the test comment, `docs: the OpenAPI says X-Workspace is Sf-Workspace's alias`, then the golden on its own, `test: golden for the X-Workspace alias`.

---

### Task 4: What an operator and a maintainer read

**Files:**
- Modify: `README.md`: the Workspaces table (99–103) and the old-names line (105)
- Modify: `AGENTS.md`: the "Behind agentgateway" rule (196), item 1 of *How a caller is identified* (524–526), the old-names paragraph (532)
- Modify, inside `docs/`: `Workspaces.md` (22–28), `Deployment.md` (187–192)
- Modify: `skills/selenium-flow/references/WORKSPACES.md` (16–19), `skills/selenium-flow/references/CONFIGURATION.md` (90)
- Modify: `CHANGELOG.md` (`## [Unreleased]`: the sf-headers line at 29, and one new line)
- Test: `tests/test_readme.py`, `tests/test_skill.py`, `tests/test_wiki.py`

**Interfaces:** none produced.

Content:
- **The connector row**, in README's table, `Workspaces.md`'s and `WORKSPACES.md`'s, after the header row, in each file's own bolding: `` | **A Claude.ai connector** | a static request header `X-Workspace: research-bot` | the connector can only send allowlisted header names. A connector's header is the same for every member of the organisation, so they all share one workspace and one browser. | ``
- **The old-names line**, README:105 and `Workspaces.md:28`: *`X-Workspace` is accepted as an alias of `Sf-Workspace`, for clients such as Claude.ai connectors that can only send allowlisted header names, and `Sf-Workspace` wins when both are sent. The other old `X-` headers (`X-Browser`, …) are refused with a 400 naming the new spelling.*
- **`CONFIGURATION.md:90`**, the workspace row's *Does* column gains: *`X-Workspace` is accepted as its alias, for a client that can only send allowlisted header names; `Sf-Workspace` wins when both are sent.* The header column stays `Sf-Workspace`, and so does the example at 64.
- **AGENTS.md:196** is *Design*'s gateway sentence, in bold like the rule it replaces.
- **AGENTS.md:524–526**: *``**`Sf-Workspace`**``, a header — what an admin pins inside a credential when one credential should mean one workspace, and what the gateway sets. A repeated header with two values is refused; it reports `named_by: header`. `X-Workspace` is its alias, for a Claude.ai connector; a connector's header is the same for every member of the organisation, so they all share one workspace and one browser.*
- **AGENTS.md:532**, the old-names paragraph: *The old names are refused, not ignored (spec 2026-10-29-sf-headers, rulings 2 and 9): any `X-` header that was ours and has no alias (`X-Browser`, `X-Version`, `X-Window-Width`, `X-Window-Height`, `X-Page-Load-Timeout`, `X-Script-Timeout`), anywhere in a request, is a 400 naming each new spelling, even beside a new name. `X-MCP-Resources` is shared with mcp-kb and keeps its name. The session names from before 10-09, `X-Session-Key` and `?session=`, are retired: the server does not know them, so a request sending one names nothing by it (ruling 10, revised).* Then, as its own paragraph, the spec's quoted rule word for word, from "**An `X-` name is an alias only when…**" to "(spec 2026-11-12-x-workspace-alias)."
- **`Deployment.md:187–192`**: *Design*'s gateway sentence replaces 187–189 up to "refused." The rest reads: *A Claude.ai connector may send `X-Workspace` as a static request header; a connector's header is the same for every member of the organisation, so they all share one workspace and one browser. Without one, it reaches this server through the `-pub` gateway route, which names the workspace from `?workspace=`, or from the signed-in user when the URL names none, and sends it as `Sf-Workspace`.* The `mcp.provider` sentence before it stays.
- **CHANGELOG**, under `## [Unreleased]` (ruling 11). Both sf-headers and this change land in one release, so the notes must not contradict each other:
  - In the sf-headers line (29), "the `X-` names are refused with a 400 naming the new one" becomes "the other `X-` names are refused with a 400 naming the new one". Nothing else in that line changes.
  - Directly after it, one new line, word for word: ``- `X-Workspace` is accepted as an alias of `Sf-Workspace`, for clients such as Claude.ai connectors that can only send allowlisted header names.``
- `SKILL.md`, `TROUBLESHOOTING.md`, `Installing.md` and every other mention of `Sf-Workspace` do not change (ruling 4: `Sf-` stays the name examples use).

- [ ] **Step 1: Write the content.**

- [ ] **Step 2: Check nothing was missed**

Run: `grep -rniE "x-workspace" README.md AGENTS.md CHANGELOG.md skills kubed scripts docs --exclude-dir=superpowers --exclude-dir=saga`
Expected: only the alias's own lines: `WORKSPACE_ALIAS` and its comments, the docstring, `clients.py`'s comment, the OpenAPI description, and the lines this task wrote. Nothing says `X-Workspace` is refused. Then `grep -n "X-. names are refused\|names the workspace again" CHANGELOG.md` finds only the amended sf-headers line, reading "the other `X-` names are refused".

- [ ] **Step 3: Run every check**

Run: `python scripts/generate_wiki.py && pytest tests/test_readme.py tests/test_skill.py tests/test_wiki.py -v && pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS, and `generate_wiki.py` changes no page.

- [ ] **Step 4: Commit** the wiki pages inside `docs/` with the pointer, then `docs: X-Workspace is Sf-Workspace's alias, and the rule for an alias`, then `chore: changelog for the X-Workspace alias`.

---

## Outside this repo

The spec's *Outside this repo* list goes in the pull request's body word for word, and a person makes those changes. They can land before or after the image bump:
- kubed-io/selenium's `components/mcp/components/gateway/policy.yaml` and `policy-pub.yaml`: `x-workspace` right after the caller's `sf-workspace`;
- a Claude.ai connector, if one is wanted: a static request header `X-Workspace: <name>`, shared by everyone in the organisation.
