# The refactor round: less code, fewer comments, a leaner test suite

> **History.** Planned 2026-11-14, after the docs round, and built 2026-11-17 in one session. The
> agent flow was unavailable, so the packages below ran as subagents in git worktrees, one after
> another. Each was reviewed and merged into the branch `refactor-round`, and the round ships as
> one pull request from it. The work is parent issue #147 with a sub-issue per package. The
> Progress table is the state of the round.

## What it is for

The code and its tests end smaller than they started, and every feature is exactly as it was.
The spec in [specs/](../specs/Specification.md) says what "as it was" means: a refactor that
makes a requirement there untrue has changed behaviour.

## Rules for every package

- Work to two skills, read first: `skill://superpowers/python-refactor/SKILL.md` and
  `skill://superpowers/natural-writing/SKILL.md`.
- One kind of change per commit, and the unit suite green after each.
- A behaviour change, however small or however much better, is a stop: note it in the pull
  request and leave the code alone. A bug found on the way is reported, not fixed.
- Tool docstrings are the descriptions a model reads and the source of the generated wiki pages.
  They are behaviour. Leave them alone.
- A comments commit passes `ast_same.py` (it ships with the refactoring skill).
- A code commit leaves the tests unchanged except for imports. A test commit leaves the code
  unchanged.
- Coverage never drops below the baseline, for the package and for each module touched.
- `tests/golden/` and the OpenAPI document don't change. If one must, that is a stop.
- Where selenium-flow and mcp-kb do the same job (configuration, auth, the skills, prompts and
  agents extensions, request headers, MCP instructions), read mcp-kb's version first and move
  towards the same names and module boundaries. List each difference kept, and why, in the pull
  request. The docs round's record lists the known differences under "Differs from mcp-kb".
- The spec names code where a reader needs the boundary: about one requirement in seven mentions a
  module, function or class. A package that renames or moves one updates the spec's mention in the
  same pull request (`grep -rn "<name>" docs/superpowers/specs`). The behaviour a requirement
  states doesn't change; the name it points at may.
- A comments commit drops saga citations (`§F1.n`) with the rest of the history. When no code
  cites one, the last package removes the table of them at the end of [the ledger](Ledger.md).
- Each pull request ends with the numbers: code, comment and docstring lines before and after
  (`radon raw`), the test count, and coverage.

## Baseline (main at `4603a3a`, 2026-11-14)

| What | Now |
|---|---|
| Python, `kubed/selenium_flow` and `scripts` | 119 files; 23,934 code, 3,594 comment, 6,299 docstring lines |
| Comment and docstring lines per 100 of code | 41 |
| Complexity (radon) | 82 functions at C, 11 at D, 3 at E |
| Unit tests | 4,579 pass, 31 skipped, 191 s |
| Coverage | 97% of 14,461 statements |

Two things the tools already settled: ruff's `UP`, `SIM`, `C4`, `RET` and `PIE` are enforced, and
`FURB` and `PERF` find four hits; vulture's candidates are all false positives once tests and
decorator registrations count. The savings are in the comments, the repeated shapes and the tests.

## Packages

Each is a sub-issue and one pull request. R1 comes first. R2 to R9 can go in any order, one at a
time. R10 and R11 follow the code. R12 is last.

| Package | Scope | Code / comment lines | Leads |
|---|---|---|---|
| R1 | The safety net | | Regenerate the baseline. Run the unit suite three times, once in random order, and list every test that flips. Fix each at its cause, starting with `test_nobody_in_control_answers_at_once` and the control-notice test. Apply the four `FURB`/`PERF` fixes. Start the Progress table here. |
| R2 | `core/` | 3,480 / 1,638 | `core/actions.py` (1,707 lines) and `mcp/tools.py` repeat the same argument lists. |
| R3 | `flows/` | 2,806 / 1,424 | `flows/api.py` and `flows/run.py` repeat the hook arguments; `flows/engine.py` repeats "saving validates, edits on disk skip it". |
| R4 | `http/`, `routes.py`, `errors.py`, `faults.py` | 3,100 / 1,521 | The shared answer wrapper the package-restructure design promised was never built: `GET /secrets` shapes its response by hand. |
| R5 | `workspace/`, `monitor/`, `names.py`, `binding.py` | 3,533 / 1,869 | `workspace/workspaces.py` is the largest module (1,860 lines). |
| R6 | `mcp/`, `spec/`, `server.py` | 3,972 / 1,203 | Per-tool boilerplate; the skills, prompts and agents extensions against mcp-kb's (26 differences listed). |
| R7 | `capture/`, `bidi/`, `recordings/` | 2,892 / 909 | `capture/store.py` (1,196 lines). |
| R8 | `live/`, `site_data/` | 1,616 / 427 | |
| R9 | `config.py`, `secrets.py`, `redaction.py`, `urls.py`, `main.py`, `principal.py`, `scripts/` | 2,532 / 902 | Configuration against mcp-kb's (10 differences listed). |
| R10 | Tests: one set of fakes and fixtures | | Repeated setup becomes fixtures, copy-pasted fakes become one, look-alike tests become one parametrised test. |
| R11 | Tests: what proves nothing | | Duplicates and pointless tests go, each with a line naming the test that still holds the behaviour. The bench and flame-graph jobs (`bench.yml`, `integration.yml`) either fail a pull request on a real regression or go. |
| R12 | mcp-kb parity | | Read both repos' shared concerns side by side after R2 to R9. Write the recommendation: extract a shared library, or keep the pattern, with the module list and the cost either way. No code. |

In R2 to R9 the order inside a package is: comments and docstrings first (one commit per
directory, proven by `ast_same.py`), then the repeated shapes, one abstraction per commit.

## Progress

The numbers are `radon raw` over the package's scope: code lines (SLOC), and comment plus
docstring lines, as in the Packages table. R1's row is the whole of `kubed/selenium_flow` and
`scripts`. The round ships as one pull request from `refactor-round`, so no row has its own.

| Package | Issue | Pull request | State | Code lines after | Comment lines after |
|---|---|---|---|---|---|
| R1 | #148 | | merged into refactor-round | 23,933 | 9,893 |
| R2 | #149 | | merged into refactor-round | 3,428 | 986 |
| R3 | #150 | | merged into refactor-round | 2,713 | 772 |
| R4 | #151 | | merged into refactor-round | 3,015 | 861 |
| R5 | #152 | | merged into refactor-round | 3,495 | 1,626 |
| R6 | #153 | | merged into refactor-round | 3,879 | 824 |
| R7 | #154 | | merged into refactor-round | 2,843 | 868 |
| R8 | #155 | | merged into refactor-round | 1,655 | 393 |
| R9 | #156 | | merged into refactor-round | 2,477 | 661 |
| R10 | #157 | | merged into refactor-round | 36,864 | 5,230 |
| R11 | #158 | | merged into refactor-round | 36,938 | 5,273 |
| R12 | #159 | | done: the recommendation below |  |  |
| Final review |  | | done: the fixes it asked for are in the branch | 22,905 | 6,931 |

R10 and R11 count `tests/`; the table-driven folds added lines the repeats did not have, which
is why R10's code lines rose. The final review row counts
`kubed/selenium_flow` alone. Over the whole round the package went from 23,324 to 22,905 code
lines, from 3,528 to 2,296 comment lines and from 6,209 to 4,635 docstring lines. In `tests/`,
code lines are up about 60 net of the new known-bug tests and the removed benchmarks, and test
functions went from 3,257 to 3,163.

## Recommendation

R12 read both servers' shared concerns side by side after R2 to R9. Keep selenium-flow and
mcp-kb separate, with the common pattern written down as the parity rules below. What is the same
in both today is about 100 to 140 lines a side, all of it on FastMCP's middleware and extension
API, the part FastMCP is changing in 4.2 and 4.3. Everything else is one idea in two shapes, and
the 36 differences the docs round listed (10 config, 26 skills, prompts and agents) are behaviour
that R6 and R9 kept on purpose. A shared library would turn each change to those lines into three
releases (the library, then a pin bump and image build in each server), force one FastMCP range on
both, and need a second suite, for code that has changed twice in a year.

These would reopen it:

- A third FastMCP server in kubed-io that needs the extensions envelope, the request reader or the
  handshake middleware. Three copies of one shape is when a library starts paying.
- Both servers settle on FastMCP's skills API (4.3 or later) and the same-today code, measured
  again, is over about 300 lines a side.
- A wire change both must make together, such as the agents extension leaving draft or a new
  envelope field. If that happens twice and one side lags each time, the `extensions` module moves
  to a library first.
- A bug fixed in one repository and later found unfixed in the other. Two in a year is the
  threshold (a judgment, not measured).

### Parity rules

Names

- One name for one thing in both: `complete`, `AdvertiseLegacyExtensions`, `SETTINGS`,
  `AGENT_NOT_FOUND`, `parse_agent`, `routing_hint`, `configure_logging`. The skills and agents
  extension ids are `EXTENSION_ID` and `AGENTS_EXTENSION_ID` in mcp-kb and `EXTENSION_ID` in each
  selenium-flow module; keep them, since each of those modules stands alone.
- The `tools/list` filter has two names, `HideMirrors` (selenium-flow) and `HideMirrorTools`
  (mcp-kb). Pick one at the next change to either.
- The instructions middleware keeps its two names: `InstructionsFor` has no scope, and the name
  says so.

Module boundaries

- Both keep `mcp/extensions.py` for the envelope and the legacy declaration. mcp-kb holds them in
  `mcp/skills.py` today; moving them is an mcp-kb change for an mcp-kb issue, with no behaviour
  change.
- Both keep `mcp/instructions.py` for the handshake middleware.
- "What the request says about itself" is `mcp/request.py` in mcp-kb and `mcp/clients.py` plus
  `Caller` in selenium-flow. A new request-derived setting goes in that module on each side.
- Each keeps a FastMCP-free layer and proves it with `tests/test_boundaries.py`.
- A module copied in shape from the sibling says so in its docstring, naming the sibling's file
  (selenium-flow's `mcp/extensions.py` already names mcp-kb).

Config conventions

- `ConfigError(ValueError)`, `extra="forbid"` on every model, refusal text `<prog>: <reason>`, no
  input echoed, URL userinfo masked.
- A setting that exists in both (transport, host, port, log level) has the same key and the same
  environment name. The exit codes and layering differ as behaviour and stay listed in each spec.
- Both declare every package they import. mcp-kb is short `mcp` and `pydantic`; neither declares
  `mcp-types`.
- One FastMCP range for both, moved in the same week, and one runner label (`ubuntu-26.04`).

Header conventions

- A product-prefixed header first (`Sf-`, `Kb-`), an `X-` alias read only when the prefixed one
  gives nothing, and a query parameter equivalent. Both follow this today.
- `X-MCP-Resources` and `?resources=` mean the same in both, with the same five off values.
- A repeated value has one rule in both. Today it differs (selenium-flow reads the last value,
  mcp-kb the first non-empty one); the next change to either reader picks one, and the spec on
  each side states it.
- Whether naming a value in both a header and the query is refused (selenium-flow, for the
  workspace) or resolved by precedence (mcp-kb) is per setting, and each spec says which.

When one side changes a piece the two share, the pull request names the sibling's file and opens
an issue there.

## Found on the way

The docs round checked 756 requirements against the code and set aside what looked like bugs.
They are in [the docs round's record](2026-11-14-docs-round.md), under each area's drift. None is
fixed by this round: each needs Dr K's read and its own issue.
