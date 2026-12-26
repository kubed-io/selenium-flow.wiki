# Sign-in from quick-mcp, and a cleanup round

> **History.** Planned 2026-12-26 for the epic #327, with its sub-issues #324, #326 and #325. Not
> built. The sign-in's requirements are AUTH-55 to AUTH-61, *(proposed)*, in
> [auth and roles](../specs/auth-and-roles.md). The two chores have no requirements. The epic is
> one of four that share kubed-io/quick-mcp#261's sign-in: kubed-io/quick-mcp#261 builds it, and
> this epic, kubed-io/hotline#142 and kubed-io/mcp-kb#186 take it after a quick-mcp release.

## Goal

selenium-flow signs callers in on `/mcp` with kubed-mcp's `TokenAuth` and `OidcAuth`, and nobody
who runs it notices. Its own `/mcp` verifiers and its own `Principal` go. What only selenium-flow
has stays: the HTTP doors, the admin page's sign-in with `oidc.client_id` and `oidc.admin_roles`,
signed links, and a session held by one subject. Two chores go with it: the code is formatted with
`ruff format` and CI checks it, and the UI and test updates Renovate holds in #213 are taken.

## Rulings

- **Order** (Dr K, 2026-12-26): #324 first and alone, since it touches about 237 files. Then #326.
  #325 last, once quick-mcp is released with kubed-io/quick-mcp#261.
- **What quick-mcp settled for selenium-flow** (Dr K, 2026-12-26): a JWT with no `sub` is
  `preferred_username:<name>`; a `sub` that is not a string is refused; `OIDC_JWKS_URI` may be
  `http`; `mcp.websocket_route` is checked at its handshake unless it is declared `public=True`.
- **The config does not change** (#325): every `auth` and `oidc` key, environment variable and
  argument keeps its name and meaning, and `oidc` still needs `auth.token` here (AUTH-46).
- **Nothing shown or stored changes** (the goal): kubed-mcp's `token` and `anonymous` principals
  are read as `admin` and as no principal (AUTH-56), and the subjects `admin` and `default` stay
  (AUTH-57), so a session opened before the upgrade keeps its holder. The one exception is a
  session held by a JWT whose `sub` was `anonymous`, which kubed-mcp now refuses.
- **Formatting in a commit of its own** (Dr K, 2026-12-26, after kubed-io/quick-mcp#259): listed in
  `.git-blame-ignore-revs`, and merged with a merge commit, never a squash. The same holds for the
  epic's pull request into `main`, or the listed commit is not the one `main` has.
- **No commit by an agent touches `.github/`.** Two edits there are Dr K's, given below.

## Open, for Dr K

All three are #325's, so none holds up waves 1 and 2. The rows say the recommended answer until
he gives his.

1. **A JWT whose `sub` is `default`** (AUTH-57). kubed-mcp lets it in, where selenium-flow refused it.
   Recommended: let it in as the subject `default`. OIDC needs the token, so it meets an open
   server's callers only in sessions opened while the server was open, and its own name still
   passes over `default` (WS-82), so without a valid username it must name a session. The other
   answer refuses it where a session is reached, a check of selenium-flow's own whose status and
   wording are still to write.
2. **The admin door's JWT** (AUTH-58). Recommended: the admin door keeps a verifier of its own, as
   #325's "stays" and the epic's "beyond the admin page's" say, and nobody notices; the cost is a
   second JWKS cache and the verifier's code. The other answer takes the caller from kubed-mcp's
   `principal()` and checks only `azp` and `oidc.admin_roles`: no verifier stays, but `oidc.roles`
   then gates the admin page too.
3. **The Token door's token** (AUTH-59). Recommended: it keeps its own compare, so a bare
   `Authorization: <token>` still works on the HTTP routes, as `Authentication.md` tells people. The
   other answer admits only a caller kubed-mcp signed in as `token`, which needs `Bearer`, and
   leaves no token compare but the admin page's. The epic's "no token or JWT check of its own,
   beyond the admin page's" holds to the letter only with that answer.

## The waves

| Wave | Sub-issue | Requirements | Starts when |
|---|---|---|---|
| 1 | #324 Format the code with ruff, and check it in CI | none | now, with no other branch open |
| 2 | #326 Take the held front-end and test updates | none | #324 has merged into `issue-327` |
| 3 | #325 Take sign-in from quick-mcp in place of our own | AUTH-55 to AUTH-61 | #326 has merged, and quick-mcp is released with kubed-io/quick-mcp#261, kubed-io/quick-mcp#269 included |

None of the three overtakes another open issue. #66 (roles for a workspace and for each tool)
builds on #325 and comes after this epic. #213 is Renovate's dashboard and stays open.

## Wave 1: #324, the formatting

What it leaves: `ruff format --check .` passing on the whole checkout, the tests passing unchanged,
and the lint and unit suite as before.

- `pyproject.toml` gains `[tool.ruff.format]` with `exclude = ["*.md", "docs/**"]`, so ruff leaves
  Markdown and the wiki submodule alone, as kubed-io/quick-mcp#259 did. The `test` extra pins ruff
  to the range quick-mcp uses, `ruff>=0.17.8,<0.18`, because a new ruff minor can change its style
  and turn CI red with no change here.
- The formatting is one commit with nothing else in it. A later commit lists its full hash in
  `.git-blame-ignore-revs`, under a comment naming #324.
- `CONTRIBUTING.md`: the Commands table gains `ruff format .`, and the CI table's `Test results` row
  says it checks the formatting too.
- No changelog line: the pull request takes the `no changelog` label. A Ledger entry says what
  shipped.
- **Dr K's edit**, on the branch before the review: in `.github/workflows/test.yml`, after the
  `Lint` step of the `test` job, a step `- name: Format` that runs `ruff format --check .`. #324
  names the Lint workflow, as hotline has it, but here `lint.yml` runs no ruff: `ruff check .` is a
  step of `test`, whose legs the required check `Test results` gathers, so the format check sits
  beside it and blocks a merge as the lint does. The sub-issue's last task gives the exact diff in
  its comment.
- **Dr K merges its pull request** with a merge commit. Its approval from the epic's agent is held
  back for that.

## Wave 2: #326, the held updates

What it leaves: the admin page and the MCP App built and working, their size budgets met, and the
UI's tests and the unit suite passing.

- `ui/package.json` and its lock take `globals` 17.15.1, `svelte-check` 4.8.2, `vite` 8.4.5,
  `marked` 18.4.4, `@sveltejs/vite-plugin-svelte` 7.4.0, `svelte` 5.63.0, `typescript-eslint`
  8.77.0 and `@modelcontextprotocol/ext-apps` 2.2.0, or whatever #213 lists when it starts. An
  update it does not take gets a written reason in the pull request and in the Ledger entry.
- `marked` draws the document view and `ext-apps` is the MCP App's host bridge (UI-2, UI-60), so
  these two get a look in a browser: a document renders, and the App opens and shows a session.
- When a size budget no longer fits, it moves by the rule in `ui/scripts/size.mjs`, as the
  2026-11-27 UI round did.
- No changelog line unless a person would notice a change; dependency work takes `no changelog`.
- **Dr K's edit:** the Redis image for the integration tests is in `.github/workflows/integration.yml`:
  `image: redis:8.12.0` becomes `image: redis:8.12.2`. The sub-issue's comment gives the diff, or
  Dr K approves Renovate's own pull request for it in #213.

## Wave 3: #325, sign-in from quick-mcp

What it leaves: a deployment that upgrades with no change to its config, sessions held by the same
subjects, the admin page signing in as before, signed links working, and no `/mcp` verifier or
`Principal` of selenium-flow's own. Built against the quick-mcp release that carries
kubed-io/quick-mcp#261 with its last wave, kubed-io/quick-mcp#269, which adds `public=True` to
`mcp.websocket_route`; AUTH-59 needs it. Until then its plan can be written against quick-mcp's branch `issue-261`:
`kubed/mcp/auth.py`, its spec area `auth` and the guide *Signing in* in its wiki.

- **The pin.** `kubed-mcp` moves to the range of that release in all three places in
  `pyproject.toml` (`test_packaging` holds them equal).
- **Components** (AUTH-55, AUTH-60). The server adds `TokenAuth()` and `OidcAuth()`. selenium-flow
  registers its `oidc` section as kubed-mcp's `OidcSettings` plus `client_id` and `admin_roles`, and
  drops its own `auth` section for kubed-mcp's. `config.oidc_problem` keeps AUTH-46 and AUTH-47 and
  drops what kubed-mcp's validator now refuses. `Configuration.md` is regenerated with
  `scripts/generate_wiki.py`.
- **The principal** (AUTH-56, AUTH-57). `principal.py` keeps only what maps kubed-mcp's `Principal`
  to selenium-flow's words: `subject_of`, the status `workspace://current` and `GET /browser` show,
  and the `opened_by` value. `Caller` carries kubed-mcp's principal, read in `mcp/clients.py` with
  `principal()`. Every importer of the old `Principal` and `ADMIN` follows.
- **The doors** (AUTH-58, AUTH-59). `http/auth.py` loses `ServerTokenVerifier`, `PrincipalToken`, the
  `MultiAuth` it built and `provider()`. What stays depends on Dr K's two answers. The live socket in
  `http/admin/live.py` is declared `public=True`.
- **Logs** (AUTH-61). The `/mcp` refusals come from kubed-mcp's logger; `tests/test_oidc_http.py`
  reads them there.
- **Tests.** Those that test what kubed-mcp now owns go: the `/mcp` token and JWT checks in
  `tests/test_auth.py`, and `tests/test_principal.py` beyond the mapping. Those for the admin door,
  signed links, the live socket and holders stay, and a test proves a session record written with
  each holder (`admin`, `default`, a `sub`, a `preferred_username:`) is reached by the same caller
  after the change, and that one held by the `sub` `anonymous` is reached by no JWT.
- **Docs.** AUTH-55 to AUTH-61 lose *(proposed)*, and the rows they replace become pointers or
  change as they say. AUTH-11's opening names `OidcVerifier`, whose rule is
  then the admin door's alone. Other places that cite what moves: AUTH-4's `/mcp` row (AUTH-8), AUTH-10
  (AUTH-17), AUTH-49's reserved `sub`, WS-82's reserved subjects, ERR-34 and ERR-35 (AUTH-49);
  `config.md`'s OIDC rules, which name `oidc_problem`, `http_auth.doors` and why no root validator is
  used; and `runtime.md`'s limits row for the `nbf` leeway and the JWKS floor. kubed-mcp's plan
  (its decision 13) says FastMCP refuses an `nbf` more than 30 seconds ahead before any check of
  ours, so AUTH-11's 60 seconds may never have held: check it against FastMCP and write what is
  true, with a Mismatch where the admin door's verifier differs. In
  [Specification.md](../specs/Specification.md): the AUTH row of the area index, the glossary's
  "Principal, door", `principal.py` in the architecture table and step 1 of "How a tool call
  travels". On the wiki: `Authentication.md` says that a gateway in front must pass the token on
  (agentgateway's `backend.auth.passthrough`), and anything a person would notice.
- **Changelog.** One `Changed` line for what a caller can notice: a JWT whose `sub` is not a string,
  or is `anonymous`, is refused on `/mcp`; a half-set `oidc` is refused in kubed-mcp's words; and one
  line at start names the sign-in.

## Done

- A deployment upgrades without touching its config, and sessions keep their holders but for the
  `anonymous` exception in AUTH-57.
- selenium-flow has no token or JWT check of its own on `/mcp`. Off it, it keeps only what Dr K's
  answers to questions 2 and 3 leave.
- No update is left waiting in #213 without a reason.
- CI checks the formatting.
- The epic's pull request into `main` is merged with a merge commit, so `.git-blame-ignore-revs`
  names a commit `main` has.
