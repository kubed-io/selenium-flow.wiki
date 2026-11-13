# The explorer: an agent that tries a flow first: Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** `plugin/agents/explorer.md` ships, so `agents/list` names `explorer` and `agents/get explorer` returns its instructions, a `medium` routing hint and `io.kubed/agent` with the skill's URI. A test holds the file to the rulings.

**Architecture:** There is no new code. The file is YAML frontmatter, which #119's `mcp/agents.py` loads and serves, and a Markdown body, which is prompt for the subagent. A new `tests/test_explorer.py` loads the shipped file through `agents.load` and the in-memory `Client`, and pins the tool list, the URIs, the routing hint and the report's shape.

**Tech Stack:** Python 3.11+, pytest, FastMCP 4's in-memory `Client`, #119's `kubed.selenium_flow.mcp.agents`. No `ui/` change.

**Spec:** `docs/superpowers/specs/2026-11-13-explorer-agent-design.md`. Dr K approved the draft on #129 on 11-13 (Rulings 1–8). It was finished this round, not replaced. Checking it against the code added *Checked against the code* and three *(call)*s:
- a taken flow name is any name `flow://flows` lists;
- the body names no tool it does not have;
- a URI it cannot read is reported.

It also added tests 6–9, from this plan's Review Focus. The spec's *The design* is the copy: the frontmatter block is exact, and the body's prose is written from its numbered items and sections.

## Global Constraints

- **The build waits for #119 and #114.** Neither is on the branch as this plan is written. Task 1 Step 1 checks, and stops if either is missing.
- **No code changes.** `mcp/agents.py`, `flows/`, `flows_here`, the skill and the prompts do not change (spec, *Non-goals*). If a test here cannot pass without such a change, stop and say so in the PR.
- **The tools are Ruling 3's, verbatim.**
  - In: `open_session`, `navigate`, `extract`, `outline`, `screenshot`, `interact`, `write`, `press_key`, `frame`, `dialog`, `await_control`, `run_flow`, `save_flow`, `execute_script`.
  - Out: `end_browser`, `delete_flow`, `resize`, `save_site_data`, `upload_file`, `drag`, `print`, `keep_file`, `show`, `assert`, `network_body`.
  - Names are bare, with no `mcp__` prefix (Ruling 5).
- **`model: sonnet`, `maxTurns: 40`, `skills: [selenium-flow]`** (Ruling 8).
- **The report's headings are `**Found:**`, `**Flows used:**`, `**Flows saved:**`, `**Couldn't:**`, `**Browser:**`**, in that order. `Couldn't` uses the ASCII apostrophe.
- **Every URI in the body is in backticks**, a template in its template form (`flow://flows/{name}`), and every tool it names is in backticks.
- No integration test, and `tests/integration/` does not change (AGENTS.md, *less is more*). Never edit `.github/`.
- Earlier specs and plans, `docs/saga/` and the shipped CHANGELOG sections are history and are not edited.
- The checks, as CI runs them:
  - `test.yml`: `ruff check .` and `pytest`. The integration tests need a Grid and run in CI.
  - `lint.yml`: `python scripts/generate_openapi.py` succeeds. Nothing here changes it.
  - `pr.yml`: a new line under `## [Unreleased]`.

## Review Focus

1. **The body tells the subagent to call a tool it was not given**, such as `end_browser` or `assert`. A person expects the explorer never to be sent for a tool its host withheld, which would fail it mid-run. Task 2 pins it (`test_it_names_no_tool_it_does_not_have`).
2. **A URI in the body that the server does not serve**, such as a misspelt reference or `flow://flow/x`. A person expects every URI the explorer is told to read to read back. Task 2 pins it (`test_every_uri_it_names_is_served`).
3. **A host-qualified tool name** (`mcp__selenium-flow__navigate`) in `tools` or the prose. A person expects the `kb-agents` mod's prefix to be the only one. Task 1 pins it (`test_no_name_is_host_qualified`).
4. **An edit that drops or renames a report heading.** A person expects the main agent to get the same five headings every time. Task 2 pins it (`test_the_report_has_its_five_headings_in_order`).
5. **An edit to the description that loses the browser rule or the named-step rule.** Until #94, the description is one of only two places sharing is said, and the only place a main agent learns to name a step. A person expects both to stay. Task 1 pins it (`test_the_description_carries_both_rules`).

---

### Task 1: The file's frontmatter, and the tests that hold it to the rulings

**Files:**
- Create: `plugin/agents/explorer.md` (frontmatter only, so the body is blank)
- Create: `tests/test_explorer.py`

**Interfaces:**
- Consumes (#119): `agents.load(base: Path | None = None, skills: Collection[str] = ()) -> list[Agent]`; `Agent.name`, `Agent.card` (`{"name", "description", "capabilities"}`, description whitespace-collapsed), `Agent.detail` (`{"agent", ["instructions"], ["modelRoutingHint"], "tools", "_meta"}`); `agents.agents_path() -> Path`; `agents.META_KEY == "io.kubed/agent"`; the skip log line `agent file %s is skipped: …`. Also the `server` fixture in `tests/conftest.py`.
- Produces, in `tests/test_explorer.py`, for Task 2:
  - `IN: set[str]`, `OUT: set[str]` (Ruling 3), `MIRROR = {"list_resources", "read_resource"}`, `SKILL_URI = "skill://selenium-flow/SKILL.md"`;
  - `shipped() -> agents.Agent`, which is `next(a for a in agents.load(skills={"selenium-flow"}) if a.name == "explorer")`, so a second agent later does not break it;
  - `front() -> dict`, which is `shipped().detail["_meta"][agents.META_KEY]["frontmatter"]`;
  - `async request(client, method, **params) -> dict`, written out the way `tests/test_skills_extension.py:40-47` writes it (`ExtensionParams` with `extra="allow"`), not imported.

- [ ] **Step 1: Check that the build can start**

Run: `test -f kubed/selenium_flow/mcp/agents.py && grep -rq flows_here kubed/ && test -d plugin/skills/selenium-flow && echo ready`
Expected: `ready`. If it prints nothing, #119 or #114 is not on the base yet. Stop and say which in the PR.

- [ ] **Step 2: Write the failing tests** in `tests/test_explorer.py` (`pytestmark = pytest.mark.unit`), with the module docstring naming the spec and saying these tests are the only place a broken agent file is caught, since `agents.load` skips one and logs it.

```python
def test_it_loads_strictly(caplog):  # spec test 1
    caplog.set_level(logging.WARNING)
    files = sorted(agents.agents_path().glob("*.md"))
    loaded = agents.load(skills={"selenium-flow"})
    assert "explorer.md" in [p.name for p in files]
    assert len(loaded) == len(files)
    assert "explorer" in [a.name for a in loaded]
    assert "is skipped" not in caplog.text
    assert front()["model"] == "sonnet"
    assert front()["maxTurns"] == 40
    assert front()["skills"] == ["selenium-flow"]

async def test_every_listed_tool_exists(server):  # spec test 2
    registered = {t.name for t in await server.mcp.list_tools()}
    assert set(front()["tools"]) <= registered

def test_the_tools_are_ruling_3s():  # spec test 3
    tools = front()["tools"]
    assert len(tools) == len(set(tools))
    assert set(tools) == IN
    assert not set(tools) & OUT

async def test_it_routes_as_medium(server):  # spec test 5
    async with Client(server.mcp) as client:
        got = await request(client, "agents/get", name="explorer")
    assert got["modelRoutingHint"] == {"role": "medium", "vision": False}
    assert got["_meta"]["io.kubed/agent"]["frontmatter"] == front()

def test_no_name_is_host_qualified():  # spec test 6, Review Focus 3
    text = (agents.agents_path() / "explorer.md").read_text(encoding="utf-8")
    assert "mcp__" not in text
    assert all(re.fullmatch(r"[a-z_]+", t) for t in front()["tools"])

def test_the_description_carries_both_rules():  # spec test 9, Review Focus 5
    description = shipped().card["description"]
    assert "do not call selenium-flow tools until it reports" in description
    assert "you may submit the search form" in description
```

- [ ] **Step 3: Run them to see them fail**

Run: `pytest tests/test_explorer.py -v`
Expected: FAIL. There is no `explorer.md`, so `shipped()` raises `StopIteration` and `test_it_loads_strictly` fails on `"explorer.md" in …`.

- [ ] **Step 4: Write `plugin/agents/explorer.md`**: the frontmatter block from the spec's *The file*, exactly, and nothing after the closing `---` but a newline.

- [ ] **Step 5: Run the tests and the suite**

Run: `pytest tests/test_explorer.py tests/test_agents_extension.py tests/test_packaging.py -v && pytest && ruff check .`
Expected: PASS. `test_every_plugin_file_is_matched_by_package_data` (#119) now sees `agents/explorer.md` and passes. If a #119 test asserts that the shipped `plugin/agents/` is missing, it is the one #119 test this task may change: it now holds `explorer`.

- [ ] **Step 6: Commit** `feat: the explorer agent's frontmatter, its tools pinned by a test`.

---

### Task 2: The body, and the words that announce it

**Files:**
- Modify: `plugin/agents/explorer.md` (the body)
- Modify: `tests/test_explorer.py`
- Modify: `README.md` (after line 148, the Skills extension's paragraph); `AGENTS.md` (after #119's agents-extension paragraph); `CHANGELOG.md` (`## [Unreleased]`, first line)

**Interfaces:**
- Consumes: `IN`, `OUT`, `MIRROR`, `SKILL_URI`, `shipped()`, `request` (Task 1); `skill.skill_path() -> Path` (`kubed.selenium_flow.mcp.skill`).
- Produces: nothing later tasks use.

- [ ] **Step 1: Write the failing tests**, appended to `tests/test_explorer.py`. `body()` is `shipped().detail["instructions"]`.

```python
HEADINGS = ["Found", "Flows used", "Flows saved", "Couldn't", "Browser"]
QUOTED_URI = re.compile(r"`([a-z]+://[^`]+)`")
QUOTED_NAME = re.compile(r"`([a-z_]+)`")

async def test_it_names_the_skill_by_uri(server):  # spec test 4
    assert f"`{SKILL_URI}`" in body()
    async with Client(server.mcp) as client:
        got = await request(client, "agents/get", name="explorer")
    assert got["_meta"]["io.kubed/agent"]["skills"] == {"selenium-flow": SKILL_URI}
    assert got["instructions"] == body()

async def test_it_names_no_tool_it_does_not_have(server):  # spec test 7, Review Focus 1
    known = {t.name for t in await server.mcp.list_tools()} | OUT | MIRROR
    named = set(QUOTED_NAME.findall(body() + " " + shipped().card["description"]))
    assert named & known <= IN, named & known - IN

async def test_every_uri_it_names_is_served(server):  # spec test 8, Review Focus 2
    text = body()
    named = set(QUOTED_URI.findall(text))
    assert text.count("://") == len(QUOTED_URI.findall(text)), "a URI outside backticks"
    assert {SKILL_URI, "skill://selenium-flow/references/FLOWS.md",
            "workspace://current", "flow://flows", "flow://flows/{name}"} <= named
    async with Client(server.mcp) as client:
        served = {str(r.uri) for r in await client.list_resources()} | {
            getattr(t, "uri_template", None) or t.uriTemplate
            for t in await client.list_resource_templates()}
    for uri in named:
        if uri.startswith("skill://selenium-flow/"):
            assert (skill.skill_path() / uri.removeprefix("skill://selenium-flow/")).is_file(), uri
        else:
            assert uri in served, uri

def test_the_report_has_its_five_headings_in_order():  # spec test 9, Review Focus 4
    text = body()
    at = [text.find(f"**{h}:**") for h in HEADINGS]
    assert -1 not in at, dict(zip(HEADINGS, at))
    assert at == sorted(at)
```

The template-listing line is the same as `tests/test_show_inventory.py:85-88`, and takes the same comment.

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_explorer.py -v`
Expected: FAIL. The body is blank, so `detail` has no `instructions` and the four new tests raise `KeyError`. Task 1's tests still pass.

- [ ] **Step 3: Write the body** under the frontmatter, from the spec's *The body* (items 1–8), *Steps that change the site*, *When it stops* and *The report*, written to the subagent in the second person, with these sections:
  - `# Explorer`: one short paragraph. It works for a main agent, in that agent's workspace and browser, and it hands back a short report, not pages.
  - `## Before anything`: item 1, with both skill URIs and the *(call)* on a URI it cannot read.
  - `## The browser`: items 2, 6 and 7. `workspace://current`, `open_session` with no arguments and only when no session is open, one `await_control`, and leaving the browser open. It must not name `end_browser`.
  - `## Flows first`: items 3 and 4. It defers to the skill for #114's rule and does not restate it, beyond "never run a flow only because it is hinted" and "never invent a value".
  - `## Saving flows`: item 5, with `flow://flows`, the taken-name rule, and `sites` and `paths`.
  - `## Steps that change the site`: the spec's four bullets, with its two examples quoted.
  - `## When to stop`: the spec's five stops.
  - `## The report`: about 200 words, the five headings as bold `**Found:**` lines in order, each with the spec's one-line meaning, and the *Browser* line's "origin and path, no query string".

  Keep it under about 600 words: it is read on every run, and the skill holds the detail. Every tool and URI is in backticks. A flow's page is `flow://flows/{name}`.

- [ ] **Step 4: Run the tests**

Run: `pytest tests/test_explorer.py -v`
Expected: PASS, all ten.

- [ ] **Step 5: The words**, each copy exact:
  - `README.md`, a new paragraph after "…and can verify every file it reads.": *A client that implements the agents extension finds the **explorer** through `agents/list`: a subagent that explores a site in your workspace, runs the flows that fit each page, saves new ones, and reports back briefly.*
  - `AGENTS.md`, one line after #119's agents-extension paragraph: *The **explorer** (`plugin/agents/explorer.md`, spec 2026-11-13-explorer-agent) is the first agent: its `tools` are the bare names Dr K ruled, pinned by `tests/test_explorer.py`, and it drives the caller's own browser, so the caller must not drive while it runs, until #94 lets a subagent pin a session of its own.*
  - `CHANGELOG.md`, the first line under `## [Unreleased]`: ``- An explorer agent, served through `agents/list`, explores a site for a main agent, using and saving flows.``

- [ ] **Step 6: Run every check**

Run: `pytest && ruff check . && python scripts/generate_openapi.py`
Expected: PASS. `git diff --stat` shows only the five files of Tasks 1 and 2, and no `openapi.yaml`.

- [ ] **Step 7: Commit** `feat: the explorer's instructions, announced in the README and changelog`.

---

## After merge

- The spec's *Live check after deploy*, in-cluster from the pod: a legacy `initialize` declares the extension, `agents/list` names `explorer`, `agents/get explorer` carries `modelRoutingHint` and `io.kubed/agent`, and `skill://selenium-flow/SKILL.md` reads back.
- *Outside this repo* goes in the PR body for a person: claude-control `kb-agents` reads `io.kubed/agent`, learns selenium-flow's in-cluster `url`, prefixes the bare `tools`, and grants the host's resource reader. #94's `Sf-Session: explorer` is the follow-up.
- Once the mod lands, delegate one exploration from Claude Code against the admin page: the report has the five headings, and a flow it saved shows in `flows_here` on the next visit.
