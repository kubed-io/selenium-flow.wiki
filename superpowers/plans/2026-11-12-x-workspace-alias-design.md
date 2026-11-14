# Request headers: `X-Workspace` is an alias of `Sf-Workspace`

> **History.** Shipped in #103 and #120. What it asked for now lives in the living spec:
> [surfaces](../specs/surfaces.md) (SURF-9 to SURF-11, SURF-14). Rulings 1 to 3 and 6 (an alias
> that `Sf-Workspace` beats, and that is a header in every other rule) are SURF-9; ruling 4 and 5
> (an alias only where a supported client cannot send the `Sf-` name) are SURF-10; ruling 7 and 8
> (no second OpenAPI parameter, the words name `Sf-Workspace`) are SURF-14; ruling 9 (a task's
> worker ignores a saved `X-Workspace`) is WS-5. Ruling 10 and 11 are about documents and the
> changelog, which hold them.
> **Overtaken:** nothing.

**Status: SETTLED 2026-11-12, issue #103.
Rulings 1-4 are Dr K's, from the issue thread of 11-12. Ruling 5 was proposed
by the agent and confirmed by Dr K on 11-12, who gave its wording for
AGENTS.md. Rulings 6-10 are the agent's calls, confirmed by Dr K on 11-12.
Approved by Dr K on 11-12, with the fixture names for the tests; finished on
#120 against the code, where Dr K added ruling 11 on 11-13; built by
`docs/superpowers/plans/2026-11-12-x-workspace-alias.md`.**
This spec builds on `2026-10-29-sf-headers-design.md` and reverses its
ruling 2 ("no aliases") for one header, on purpose.

## Brief

Claude.ai custom connectors can send up to four fixed request headers (the
`static_headers` beta). They are sent on every request, alongside OAuth when the
connector uses it. The name of each one has to be on an allowlist Anthropic
keeps. A name that is not on it is refused when the connector is saved, and
adding one means contacting Claude support
([add-unlisted](https://claude.com/docs/connectors/custom/add-unlisted),
[authentication](https://claude.com/docs/connectors/building/authentication),
[anthropics/claude-ai-mcp#10](https://github.com/anthropics/claude-ai-mcp/issues/10)).

`x-workspace` is on that list, in its tenantRouting group. `sf-workspace` is
not. Since the sf-headers spec, the server answers `X-Workspace` with a 400, so a
Claude.ai connector has no header it can use to name its workspace.

The sf-headers spec's ruling 12 assumed Claude.ai never sends a header. That is
no longer true.

## Research that shaped it

Checked against the code on 2026-11-12.

- **The allowlist** ships in claude.ai's frontend bundle (`shared-p-m-0-*.js`,
  read 2026-11-02). The full list is in issue #103. Matching is
  case-insensitive. Of our seven old names, only `X-Workspace` is on it.
  `x-workspace-id` is on it too, with the same meaning.
- **`OLD_HEADERS`** (`workspace/workspaces.py:119-127`) refuses all seven old
  names, `X-Workspace` first. `_old_headers` (`:280-288`) turns the ones a
  request carries into one refusal. `from_request` (`:223-224`) clears the name
  when any of them is present.
- **`from_request`** (`:208-222`) reads `WORKSPACE_HEADER` and `?workspace=`.
  Both at once is `BOTH`, and two distinct values in one place is `_two_names`.
  `named_by` is `header` or `query`.
- **A task's worker** (`mcp/clients.py:73-81`) has no request, only the snapshot
  of its submission's headers. It pops `CARRIED` and `WORKSPACE_HEADER`, and puts
  the carried value in the header's place, so only what `Carry` wrote at
  submission names the worker. An `x-workspace` left in the snapshot would name
  the worker once the alias is read, and nothing pops it.
- **The OpenAPI header parameter** (`spec/schemas.py:202-214`) says "Its old
  name, X-Workspace, is refused with a 400". `test_openapi.py:68` asserts
  `X-Workspace` is not a parameter name.
- **The gateway** (kubed-io/selenium `components/mcp/components/gateway`,
  `policy.yaml` and `policy-pub.yaml`) sets `sf-workspace` from the first of
  `?workspace=`, the caller's `sf-workspace`, or the token's user. It does not
  read `x-workspace`, and it forwards it untouched, so the header reaches the
  server beside the gateway's `sf-workspace`.
- **The docs that say `X-Workspace` is refused or that Claude.ai sends no
  header:**
  - README.md:105;
  - the wiki's `Workspaces.md:28` and `Deployment.md:187-192`;
  - AGENTS.md: the "Behind agentgateway" rule line, and *How a caller is
    identified*;
  - the module docstring at `workspaces.py:11-20`.

## Rulings

1. **`X-Workspace` is an alias of `Sf-Workspace`** (Dr K, 11-12). It is
   accepted, not refused.
2. **When both are sent, `Sf-Workspace` wins** (Dr K, 11-12), even when the
   values differ. The alias does not count as a second name, so `Sf-Workspace`
   plus `X-Workspace` is not the `BOTH` 400.
3. **A header is a header, alias or not** (Dr K, 11-12). `X-Workspace` takes
   `Sf-Workspace`'s place in every precedence rule that already exists. This
   spec adds no rule of its own here:
   - `X-Workspace` plus `?workspace=` is `BOTH` (400);
   - `X-Workspace` given twice with different values is `_two_names` (400),
     unless `Sf-Workspace` is present, which wins (ruling 2);
   - at the gateway, `x-workspace` comes right after the caller's
     `sf-workspace`.
4. **Well-known `X-` names are not deprecated** (Dr K, 11-12). We prefer `Sf-`
   names (RFC 6648), and that does not mean deprecating a well-known `X-`
   header. Some headers are simply well known as `X-…`, and Claude.ai's
   connector allowlist proves it. A well-known `X-` name stays an alias of our
   `Sf-` name. `Sf-` is still the recommended name in docs and examples. This
   is written down as a rule, so the next header follows it too.
5. **What "well known" means** (agent's proposal, confirmed by Dr K, 11-12, in
   his words): **an `X-` name is an alias only when a client we support can't
   send our `Sf-` name and that `X-` name is its only way to say the same
   thing; at most one alias per `Sf-` name.** It goes into AGENTS.md as written.
   Two things follow from it:
   - `X-Browser`, `X-Version`, `X-Window-Width`, `X-Window-Height`,
     `X-Page-Load-Timeout` and `X-Script-Timeout` stay refused, because no
     client is limited to them. The sf-headers spec's ruling 11 still applies to
     the generic ones.
   - `x-workspace-id` is not added. A client that can send it can send
     `x-workspace`, and `Sf-Workspace` already has its one alias.
6. **`named_by` stays `header`** for either name (agent's call, confirmed). It
   says which mechanism named the workspace, not which spelling was used.
7. **The OpenAPI document gets no second header parameter** (agent's call,
   confirmed). `Sf-Workspace`'s description says that `X-Workspace` is accepted
   as an alias for clients that can send only it, and that `Sf-Workspace` wins
   when both are sent. The "refused with a 400" sentence goes. A parameter of
   its own would invite sending both, and `test_openapi.py:68` stays as it is.
8. **The words a model reads name only `Sf-Workspace`** (agent's call,
   confirmed; ruling 4). That covers `UNNAMED`, `BOTH` and the handshake
   instructions in `mcp/tools.py`.
9. **A task's worker ignores a saved `X-Workspace`, as it ignores a saved
   `Sf-Workspace`** (agent's call, confirmed). The worker branch of
   `request_values()` pops `x-workspace` too. Only `Carry`'s value names a
   worker, and a snapshot without it is unnamed. A task submitted with only
   `X-Workspace` is named at submission and carried, like one sent with
   `Sf-Workspace`.
10. **The docs warn that a connector's header is shared** (agent's call,
    confirmed). A static header on a Claude.ai connector is the same for every
    member of the organisation. It comes before the token's user (ruling 3), so
    every member lands in one workspace and drives one browser. A name is an
    address, not a credential.
11. **The release notes do not contradict themselves** (Dr K, 11-13, on
    #120). The sf-headers line is still under `[Unreleased]`, so both land in
    one release. It is amended to say "the other `X-` names are refused", and
    the new line says the alias is accepted, with no "again".

## Design

### Reading a request

In `workspace/workspaces.py`:

- **One alias, beside the name it stands for.** Next to `WORKSPACE_HEADER`, add
  `WORKSPACE_ALIAS = "x-workspace"`. Its comment cites ruling 5 and Claude.ai's
  allowlist.
- **`from_request` reads the alias only when the canonical name gives
  nothing:**

  ```python
  header = _names(headers.get(WORKSPACE_HEADER)) or _names(headers.get(WORKSPACE_ALIAS))
  ```

  Everything after that line stays as it is, which gives rulings 2, 3 and 6:
  `BOTH` with `?workspace=`, `_two_names` on whichever header was read, and
  `named_by="header"`. A blank `X-Workspace` is absent, as `_names` treats any
  blank value.
- **`OLD_HEADERS` loses its `X-Workspace` row.** The other six stay, and so does
  `_old_headers`. So `X-Workspace` beside `X-Browser` names the workspace, and
  the request is still refused, naming `X-Browser` alone.
- **The module docstring** (`:11-20`) says that `X-Workspace` is the alias, and
  why, and that the other old names are refused.

### Background tasks

In `mcp/clients.py`, the worker branch of `request_values()` (`:76-80`) also
pops `WORKSPACE_ALIAS`, imported beside `WORKSPACE_HEADER` (ruling 9). The
comment at `:73-75` says neither header in the snapshot names the worker.
`Carry` is unchanged. It builds the `Caller` at submission, so an `X-Workspace`
name is read there and written into `CARRIED`.

### Settings

No change. The `SETTINGS` headers stay `sf-…`, and the six old setting names
stay refused (ruling 5).

### Words people and machines read

- **`spec/schemas.py:208-213`**, the `Sf-Workspace` description. Keep the
  sentence about pinning in a credential and the `BOTH` sentence. Replace the
  last sentence with: "X-Workspace is accepted as an alias, for clients that can
  only send allowlisted header names (Claude.ai connectors); when both are sent,
  Sf-Workspace wins."
- **`UNNAMED`, `BOTH` and the handshake instructions** do not change (ruling 8).

## Where it lands

- **Code:** `workspace/workspaces.py`, `mcp/clients.py`, `spec/schemas.py`.
- **Generated**, regenerated rather than edited: `tests/golden/openapi.json`.
  No generated wiki page carries the header's description, so
  `python scripts/generate_wiki.py` is run and changes nothing.
- **Two stale sentences in tests:** the docstring of
  `test_sf_workspace_names_the_workspace_over_http`
  (`tests/test_routes.py:767-769`, "Claude.ai never sends it"), and the comment
  at `tests/test_openapi.py:67` ("The old name is refused"). The assertions
  stay.
- **README.md:105**, and the same line in the wiki's `Workspaces.md:28`. It
  becomes: `X-Workspace` is accepted as an alias of `Sf-Workspace`, for clients
  such as Claude.ai connectors that can only send allowlisted header names, and
  `Sf-Workspace` wins when both are sent. The other old `X-` headers are refused
  with a 400 naming the new spelling. Both tables gain a row for a Claude.ai
  connector, a static request header `X-Workspace: <name>`, with ruling 10's
  warning.
- **The wiki's `Deployment.md:187-192`.** The gateway's order gains the caller's
  `X-Workspace` after its `Sf-Workspace`. "Claude.ai never sends the header"
  becomes: a Claude.ai connector may send `X-Workspace` as a static request
  header (ruling 10's warning beside it). Without one, the `-pub` route names the
  workspace from `?workspace=` or the signed-in user, and sends it as
  `Sf-Workspace`.
- **AGENTS.md:**
  - The "Behind agentgateway" rule line becomes: the gateway sets
    `Sf-Workspace`, from `?workspace=`, the caller's `Sf-Workspace`, its
    `X-Workspace` or the token's user, and drops the query string. A caller's
    other old `X-` headers cross and are refused.
  - In *How a caller is identified*, the old-names paragraph names the six it
    refuses. "There are no aliases" is replaced by ruling 5, in Dr K's words, as
    the rule for every header:

    > **An `X-` name is an alias only when a client we support can't send our
    > `Sf-` name and that `X-` name is its only way to say the same thing; at
    > most one alias per `Sf-` name.** `Sf-` stays the name the docs and
    > examples use, and the alias loses to it when both are sent. Today there
    > is one: `X-Workspace`, because Claude.ai's connectors can send only
    > allowlisted header names, and `sf-workspace` is not one of them (spec
    > 2026-11-12-x-workspace-alias).

  - Item 1 of the same section's list (`Sf-Workspace`, a header) mentions its
    alias, with ruling 10's warning.
- **The skill:**
  - `references/WORKSPACES.md`: the table at line 19 gains the connector row;
  - `references/CONFIGURATION.md:90`: the workspace row notes the alias, and
    `Sf-Workspace` stays the example;
  - `TROUBLESHOOTING.md` is not edited: it never says `X-Workspace` is
    refused, and its "name your workspace" entry keeps `Sf-Workspace` as the
    example (ruling 4).
- **CHANGELOG `[Unreleased]`** (ruling 11):
  - the sf-headers line already there: "the `X-` names are refused with a 400
    naming the new one" becomes "the other `X-` names are refused with a 400
    naming the new one", and nothing else in it changes;
  - one new line: "`X-Workspace` is accepted as an alias of `Sf-Workspace`, for
    clients such as Claude.ai connectors that can only send allowlisted header
    names."

Earlier specs and plans, and `docs/saga/`, are history and are not edited.

## Tests (for the plan)

- **`test_workspaces.py`:**
  - `:74`, the parametrize over `OLD_HEADERS`, drops `X-Workspace` on its own.
  - `:84`: the several-old-names refusal no longer lists `X-Workspace`.
  - `:98-99` inverts: `sf-workspace: drk` with `x-workspace: desk` names
    `drk`. The tests this adds or changes use `drk` and `desk` as names, never
    a real person's (Dr K, 11-12).
  - New cases:
    - `x-workspace` alone names the workspace, with `named_by` `header`;
    - `x-workspace` plus `?workspace=` is `BOTH`;
    - `x-workspace` with two different values is `_two_names`;
    - `sf-workspace` with one value plus `x-workspace` with two names the
      `Sf-` value;
    - a blank `x-workspace` beside nothing is `UNNAMED`;
    - `x-workspace` with `x-browser` is refused, naming only `X-Browser`.
  - `:1528-1534`, the HTTP table: `X-Workspace` on `/browser` is no longer a
    refusal. It moves to a case that names the workspace over HTTP.
- **`test_await_control.py:446-450`:** a task submitted with only `X-Workspace`
  is accepted and carried. A worker test covers a snapshot that has
  `x-workspace` and no `CARRIED`: it is unnamed.
- **`test_openapi.py`:** unchanged. `X-Workspace` is still not a parameter name.
- **`test_wiki.py` and the golden file** pass against regenerated output.
- **No integration flow** (AGENTS.md): nothing a person would see break escapes
  a unit test.

## Outside this repo

These are listed in the pull request's body, and a person changes them. They
can land before or after the image bump: until the gateway reads `x-workspace`,
a connector's header loses to the gateway's own `sf-workspace`, and behind the
gateway that one comes from the user.

- **kubed-io/selenium**, `components/mcp/components/gateway`, both
  `policy.yaml` and `policy-pub.yaml`:
  - they set `sf-workspace` from the first of `?workspace=`, the caller's
    `sf-workspace`, the caller's `x-workspace`, or the token's user
    (`preferred_username`, or `azp` for a machine login);
  - `x-workspace` may go on being forwarded as it is, because the server lets
    `sf-workspace` win (ruling 2).
- **A Claude.ai connector**, if one is wanted: a static request header
  `X-Workspace: <name>`, shared by everyone in the organisation (ruling 10).

## Out of scope

- Aliases for the other six old names, and `x-workspace-id` (ruling 5).
- Renaming `X-MCP-Resources` (sf-headers spec, ruling 4).
