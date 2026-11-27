# Skill Links Tidy-up Implementation Plan

> **History.** Drafted 2026-11-27 for #241 (PR #242), part of epic #234, from #241's notes, which
> the parent approved. It tidies what #232 (PR #236) left, so it has no design of its own: the
> design is [2026-11-27-skill-links-design.md](2026-11-27-skill-links-design.md), and the part this
> change settles is below, under "Design". No draft spec was on the branch. Checked against the
> code, the notes needed four corrections, listed under "Found at plan time".

> **For agentic workers:** REQUIRED SUB-SKILL: Use skill://superpowers/subagent-driven-development/SKILL.md
> (recommended) or skill://superpowers/executing-plans/SKILL.md to implement this plan task by
> task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** PLG-76's rule tests hold the rule as written, the explorer's fallback speaks of skills and
files, PLG-14 says `<name>`, and the two ragged passages read evenly.

**Architecture:**
- `tests/test_skill.py` gains four small helpers, each tested on its own, which the two rule tests
  use in place of their substring checks.
- One sentence of `plugin/agents/explorer.md` changes. It and step 3 of
  `plugin/commands/repair_flow.md` are rewrapped.
- The spec says `<name>` in the address pattern, and PLG-76 says what a quoted row is.

**Tech Stack:** Python 3.11+, pytest, PyYAML. No dependency moves.

**Spec:** this plan's "Design", the skill-links design, and
[plugin.md](../specs/plugin.md) (PLG-11, PLG-14, PLG-76).

## Design

Notes mode: no server behaviour changes, no requirement id is added, no changelog line.

1. **The explorer's fallback.** "A URI you cannot read goes under *Couldn't*" becomes "A skill or
   file you cannot read goes under *Couldn't*". The behaviour stays: it is reported, and the
   explorer carries on from the tool results. PLG-47 does not paraphrase that sentence, so it stays
   as it is.
2. **A quoted row is whole phrases of a row, not a fragment.** A first-column cell is a list of
   triggers separated by `, ` and `; `. A row reference quotes the trigger that fits, and 14 of the
   16 in the skills quote only part of a cell: "an invalid config" is the last trigger of "A
   workspace's config (`workspace.yaml`, `flows.global`, `config_url`), an invalid config". So the
   rule is a whole-phrase rule. The quote starts at the cell's start or after `, ` or `; `, and ends
   at the cell's end or before `,`, `;` or ` (`. "an invalid config" and "A workspace's config"
   pass; "invalid config", "A workspace" and "an invalid con" fail. All 16 references pass as
   written, so no skill text changes.
3. **A section is an italic, not part of a bold.** The section check stays a match on
   `*<Section>*` in the other skill's `SKILL.md`, but not where an asterisk sits on either side, so
   `**OIDC**` doesn't count as `*OIDC*`. All four section references pass as written.
4. **No bare file in the explorer or a prompt.** Every file name in `plugin/agents/*.md` and
   `plugin/commands/*.md`, outside fenced code, sits inside the form
   `` [*<Section>* in ]`<FILE>.md` in the `<skill>` skill ``. A heading it names is a `## ` line of
   that file, matched whole, so a `### ` heading or a longer heading doesn't count. The five file
   names in those files pass as written.
5. **PLG-14 says `<name>`.** In the address pattern `skill://selenium-flow/<skill>…`, the
   placeholder becomes `<name>` wherever the spec writes it: PLG-14's five places, the reading
   requirement that cites PLG-14 in `plugin.md`, `Specification.md`'s glossary entry "Skill,
   prompt, agent" and `surfaces.md`'s line. Wording only; every id keeps its number. `plugin.md`'s layout table
   (`skills/<skill>/`) is a folder path, not the address, and stays. Code comments and
   `CHANGELOG.md` stay too.
6. **Rewraps, whitespace only, to 80 columns:** the explorer's "Before anything" paragraph, with
   item 1's sentence, and repair_flow's step 3, at its 3-space indent.

### Found at plan time

1. **The notes' exact row match, `row in rows(skill)`, would fail 14 of the 16 row references**
   (the two that quote a whole cell are "A person watching or taking over a browser in Live" and
   "Being asked to do the admin work yourself"). It would mean rewriting those 14 to quote cells of
   up to 120 characters, in nine skill files. The whole-phrase rule (Design 2) closes the gap the
   issue names, a fragment of a row, and moves no text. PLG-76 says "whose quoted words are in a
   first-column cell", which the substring check satisfied. It is edited to say whole phrases.
2. **Six goldens move, not eight.** The four `mcp` goldens (`plugin-auto-on`, `-auto-off`,
   `-legacy-on`, `-legacy-off`) record the explorer's `instructions` and repair_flow's
   `prompts/get` text. The two `-extension` ones record the explorer's `instructions` only, since
   their `prompts/get` is empty. The two `-local` ones stand both files in from disk and do not move.
3. **PLG-47 needs no edit:** it lists what the explorer reads, not the fallback.
4. **The tightened tests catch no text as it stands.** Each is proven to bite by a temporary edit
   (Task 1, Step 6) that is then undone.

## Global Constraints

- **Copy, exactly:** the explorer's paragraph and repair_flow's step 3 as Task 2 gives them.
- **Change nothing else:**
  - `build_flow.md` is #192's.
  - The extension-aware pointer and PROT-30/31 are for after #237.
  - The strings in `mcp/instructions.py` and `mcp/tools.py` stay.
  - So do the explorer's `skills:` (already `[driving-a-browser, building-flows, signing-in]`),
    `ui/` and `.github/`.
  - No skill file changes.
- **The minimum counts stay:** `found >= 25` and `found >= 5`.
- **Fix the text, not the assertion** (AGENTS.md). If a tightened test fails on real text, the text
  is wrong.
- **Goldens:** regenerated once, in Task 3's commit of their own, after the test and text commits.
- **No changelog line and no integration test** (CONTRIBUTING, "The changelog" and "Tests").
- **Spec rules** (Specification.md, "Ids"): statements only, present tense, no dates or issue
  numbers.
- **Checks:** `ruff check .` and `pytest`, as `test.yml` runs them. `ui/` is not touched.
- **Commits:** stage exact paths, never `-a`. `docs/` is committed by the workflow on the wiki
  branch `issue-241`.

## Review Focus

1. **A quote that is a whole phrase of a cell but sits inside its parenthesis,** such as
   "`flows.global`", passes Design 2's rule. That is accepted: it is still a phrase the reader finds
   in that row. Task 1's helper test records it, so the leniency is deliberate, not missed.
2. **A row reference wrapped across lines** must still match. Both rule tests collapse whitespace
   before matching, and `rows()` collapses each cell. Task 1 keeps both; the references in
   `FLOWS.md`, `CONTROL.md`, `CONFIGURATION.md` and the two `SKILL.md`s that wrap pin it.
3. **The rewrap moves a reference across a line break** (`*When a flow fails* in `FLOWS.md`` in
   repair_flow). Task 2's run of the rule tests after the rewrap pins it.
4. **A file named with a path in a prompt** (`references/SECRETS.md`, with no skill) is as bare as
   `SECRETS.md`. `FILE_NAME` takes the path with it, so `bare_files` reports it. Task 1's helper
   test pins it.
5. **A section in a heading one level deeper.** Task 1's `has_heading` test pins that
   `### When a flow fails` does not satisfy *When a flow fails*.

---

### Task 1: The rule tests hold PLG-76 as written

**Files:**
- Modify: `tests/test_skill.py`: the constants block, the two rule tests
  `test_every_cross_reference_names_what_is_there` and `test_a_file_named_in_another_skill_is_there`,
  four new helpers after `ruled_files`

**Interfaces:**
- Consumes: `IN_SKILL`, `FILE_NAME`, `CROSS`, `rows`, `body`, `unfenced`, as they are.
- Produces, in `tests/test_skill.py`:
  - `whole_phrase(row: str, cell: str) -> bool`, by Design 2:
    `re.search(rf"(?:^|[,;] ){re.escape(row)}(?=$|[,;]| \()", cell) is not None`;
  - `names_italic(text: str, section: str) -> bool`, by Design 3:
    `re.search(rf"(?<!\*)\*{re.escape(section)}\*(?!\*)", text) is not None`;
  - `has_heading(text: str, section: str) -> bool`, by Design 4:
    `re.search(rf"^## {re.escape(section)}$", text, re.M) is not None`;
  - `bare_files(text: str) -> list[str]`: each `FILE_NAME` match (group 1) whose span lies in no
    `IN_SKILL.finditer(text)` match's span, in order.

- [ ] **Step 1: Write the failing helper tests,** after `test_an_unclosed_fence_is_refused`

```python
def test_a_quoted_row_is_whole_phrases_of_a_cell():
    cell = "A workspace's config (`workspace.yaml`, `flows.global`, `config_url`), an invalid config"
    for quote in ("an invalid config", "A workspace's config", cell, "`flows.global`"):
        assert whole_phrase(quote, cell), quote
    for fragment in ("invalid config", "A workspace", "an invalid con", "config (`workspace.yaml`"):
        assert not whole_phrase(fragment, cell), fragment


def test_a_section_is_an_italic_not_a_bold():
    assert names_italic("| An OIDC issuer | *OIDC* |", "OIDC")
    assert not names_italic("**OIDC**", "OIDC")


def test_a_section_is_a_whole_heading_of_its_level():
    text = "## When a flow fails\n### Tags\n## Say what must be true here\n"
    assert has_heading(text, "When a flow fails")
    assert not has_heading(text, "Tags")
    assert not has_heading(text, "Say what must be true")


def test_a_file_named_without_its_skill_is_bare():
    assert bare_files("Read `SECRETS.md` first.") == ["SECRETS.md"]
    assert bare_files("Read SECRETS.md first.") == ["SECRETS.md"]
    assert bare_files("Read `references/SECRETS.md` first.") == ["references/SECRETS.md"]
    assert bare_files("Read `SECRETS.md` in the `signing-in` skill.") == []
    assert bare_files("*When a flow fails* in `FLOWS.md` in the `building-flows` skill") == []
```

- [ ] **Step 2: Run them to see them fail**

Run: `pytest tests/test_skill.py -k "whole_phrases or italic or whole_heading or bare" -p no:randomly`
Expected: FAIL, each with `NameError` on its helper.

- [ ] **Step 3: Add the four helpers** by the Interfaces block, each with a one-line docstring
  saying the rule it holds. Move the comment `# The three cross-skill forms (design §1), on
  whitespace-collapsed text.` from above `IN_SKILL` to above `CROSS`, which it describes.

- [ ] **Step 4: Use them in the rule tests**
  - `test_every_cross_reference_names_what_is_there`: the row assertion becomes
    `any(whole_phrase(row, cell) for cell in rows(skill))`, and the section assertion becomes
    `names_italic(body(skill), section)`. The messages stay.
  - `test_a_file_named_in_another_skill_is_there`: after collapsing `text`, assert
    `not bare_files(text)`, with the message `f"{path.name} names {bare_files(text)} without its skill"`.
    The heading assertion becomes `has_heading(file.read_text(), section)`.

- [ ] **Step 5: Run the tests to see them pass**

Run: `pytest tests/test_skill.py -p no:randomly`
Expected: PASS. Nothing in `plugin/` changed, so the two rule tests pass on today's text (Found at
plan time 4).

- [ ] **Step 6: Prove each tightened rule bites, then undo it**
  - In `plugin/commands/build_flow.md`, delete ` in the `signing-in` skill` from step 4's
    "(`SECRETS.md` in the `signing-in` skill)". Run
    `pytest tests/test_skill.py::test_a_file_named_in_another_skill_is_there`. Expected: FAIL,
    "build_flow.md names ['SECRETS.md'] without its skill".
  - In `plugin/skills/driving-a-browser/SKILL.md`, change row "an invalid config" to row
    "invalid config". Run `pytest tests/test_skill.py::test_every_cross_reference_names_what_is_there`.
    Expected: FAIL, "using-the-admin-ui has no row 'invalid config'".
  - Run `git checkout -- plugin/` and `git status --short plugin/`. Expected: no output.

- [ ] **Step 7: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 8: Commit**

```bash
git add tests/test_skill.py
git commit -m "Tests: PLG-76's rule tests refuse a row fragment, a bare file and a deeper heading (#241)"
```

### Task 2: The explorer's fallback, and the two rewraps

**Files:**
- Modify: `plugin/agents/explorer.md` (the first paragraph under `## Before anything`)
- Modify: `plugin/commands/repair_flow.md` (step 3)

**Interfaces:**
- Consumes: Task 1's rule tests, which read both files.

- [ ] **Step 1: Replace the explorer's paragraph** (from "Read the `driving-a-browser` skill" to
  "tool results tell you.") with exactly:

```markdown
Read the `driving-a-browser` skill before any browser call, and `FLOWS.md` in
the `building-flows` skill before your first `save_flow`. Read `SECRETS.md` in
the `signing-in` skill only when the hand-off names a sign-in. Where they and
this page differ, this page wins. A skill or file you cannot read goes under
*Couldn't*; carry on with what the tool results tell you.
```

- [ ] **Step 2: Rewrap repair_flow's step 3.** Its first three lines stay. From "used, it says why"
  on, it reads exactly:

```markdown
   used, it says why and what to do. *When a flow fails* in `FLOWS.md` in the
   `building-flows` skill reads a failed run; an error that is not about a
   locator is in `TROUBLESHOOTING.md` in the `driving-a-browser` skill.
```

- [ ] **Step 3: Check that repair_flow's step 3 is whitespace only**

Run: `git diff --word-diff=porcelain plugin/commands/repair_flow.md | grep -E '^[-+][^-+]'`
Expected: no output. For the explorer, the same command shows only `-URI` and `+skill or file`.

- [ ] **Step 4: Run the tests that read them**

Run: `pytest tests/test_skill.py tests/test_explorer.py tests/test_prompts.py tests/test_agents_extension.py -p no:randomly`
Expected: PASS.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: lint clean. In `pytest`, only six `tests/test_golden.py` plugin cases fail (Found at plan
time 2): the four `mcp` ones on the explorer's `instructions` and repair_flow's `prompts/get`
text, and the two `-extension` ones on the explorer's `instructions`. A `-local` case failing means
something else moved. Find it before going on.

- [ ] **Step 6: Commit**

```bash
git add plugin/agents/explorer.md plugin/commands/repair_flow.md
git commit -m "Explorer: a skill or file it cannot read goes under Couldn't; rewrap it and repair_flow's step 3 (#241)"
```

### Task 3: Regenerate the plugin goldens

**Files:**
- Modify: the `tests/golden/plugin-*.json` that Task 2 moved

- [ ] **Step 1: Regenerate**

Run: `GOLDEN_UPDATE=1 pytest tests/test_golden.py`

- [ ] **Step 2: Read the diff**

Run: `git diff --stat tests/golden` and `git diff tests/golden`
Expected: exactly `plugin-auto-on.json`, `plugin-auto-off.json`, `plugin-legacy-on.json`,
`plugin-legacy-off.json`, `plugin-auto-on-extension.json` and `plugin-legacy-on-extension.json`.
In them, only the explorer's `instructions` and, in the first four, repair_flow's `prompts/get`
text change, and only by Task 2's words and line breaks. Any other change means a task went beyond
the plan. Find it before committing.

- [ ] **Step 3: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean.

- [ ] **Step 4: Commit**, the goldens alone

```bash
git add tests/golden/plugin-*.json
git commit -m "Goldens: the explorer's fallback and the rewrapped prompt (#241)"
```

### Task 4: The spec says `<name>`, and what a quoted row is

**Files:**
- Modify: `docs/superpowers/specs/plugin.md` (PLG-11's PLG-76 bullet, PLG-14, PLG-76, and the
  reading requirement that cites PLG-14)
- Modify: `docs/superpowers/specs/Specification.md` (the glossary entry "Skill, prompt, agent")
- Modify: `docs/superpowers/specs/surfaces.md` (the line naming `skill://selenium-flow/<skill>/...`)
- Modify: `docs/superpowers/plans/2026-11-27-skill-links-design.md` (its History header only)

**Interfaces:**
- Consumes: Tasks 1 to 3, as built. Check each statement against the code before you write it.

- [ ] **Step 1: `<skill>` becomes `<name>`** in every `skill://selenium-flow/<skill>` the three
  files write (Design 5): PLG-14's five, the one in the requirement that cites PLG-14 for
  `_manifest`, and one each in `Specification.md` and `surfaces.md`. Then run
  `grep -rn 'selenium-flow/<skill>' docs/superpowers/specs`. Expected: no output.

- [ ] **Step 2: Edit PLG-76.**
  - In its second bullet, "whose quoted words are in a first-column cell of a table in that skill's
    `SKILL.md`" becomes "whose quoted words are one or more whole phrases of a first-column cell of
    a table in that skill's `SKILL.md`: from the cell's start or after a comma or semicolon, to its
    end or before a comma, a semicolon or a parenthesis". "whose italic section is in that skill's
    `SKILL.md`" stays.
  - In its third bullet, "They may also name a file in it, as" becomes "They name a file in another
    skill only together with that skill, as".

- [ ] **Step 3: Edit PLG-11's PLG-76 bullet** to match. "every row or section it quotes is in that
  skill's `SKILL.md`" becomes "every row it quotes is whole phrases of a first-column cell, and
  every section an italic, in that skill's `SKILL.md`". "every file the explorer or a prompt names in
  another skill is there" becomes "every file the explorer or a prompt names is named with its
  skill and is there". "with the section it names as a heading of that file" stays.

- [ ] **Step 4: Add to the skill-links design's History header** a paragraph:
  > PR #242 tightened the rule tests: a quoted row is whole phrases of a cell, a section an italic
  > rather than part of a bold, a heading a whole `## ` line, and a file the explorer or a prompt
  > names is named with its skill. PLG-76 says so, and PLG-14 writes the address as
  > `skill://selenium-flow/<name>`.

  The body stays.

- [ ] **Step 5: Run the checks**

Run: `ruff check .` and `pytest`
Expected: both clean, `tests/test_wiki.py` included.

- [ ] **Step 6: Commit**

```bash
git add docs
git commit -m "Spec: PLG-14 writes <name>; PLG-76 says a quoted row is whole phrases (#241)"
```

## After the tasks

- No live check: no served behaviour changes. The goldens are the check that the explorer and
  repair_flow reach a client as Task 2 wrote them.
- The PR body says: six goldens moved, not eight, and why; no skill file changed; PLG-47 is
  unchanged; `build_flow.md` stays for #192.
