# Workspace ownership and roles

> **History.** Written 2026-11-14 for issue #66. Nothing is built. Its rulings are in
> [auth-and-roles.md](../specs/auth-and-roles.md) as AUTH-50 to AUTH-54 and in
> [surfaces.md](../specs/surfaces.md) as SURF-47, all *(proposed)*. **Deferred on 2026-11-18**
> (Dr K: "I have too many questions ideas and concerns ... let's back burner the issue 66 for now,
> just take some notes"). Rulings 4 to 7 and the unruled direction below are where it stands.
> Sub-sessions (#94) went ahead without it: who shares a session is decided by its name, and a
> second token subject gets a sub-session of its own.

Status: draft. One ruling, from the programme; everything else here is open or a proposal.
Nothing is drawn in Penpot for it yet.

It meets [the multiplayer design](2026-11-13-multiplayer-sessions-design.md) (#94): a different
caller in one workspace is, by Dr K's leaning below, a different session. The questions where the
two meet are here, in Open 1 to 3, and that design points at them.

## Brief

The programme's epic E6 ([its design](2026-10-09-workspaces-and-observability-design.md), ruling
14): "A workspace created by an OIDC caller takes that caller's roles; a later caller must hold one;
the admin sees everything. Roles per surface (mcp, console, api) and per tool (`execute_script`,
`delete_flow`, secret binding) that also filter `tools/list`." Dr K, 2026-10-09, on roles: "roles
being assigned to anything as lowest priority… just have it as a ticket."

## Research

### What the server does now

- **A principal decides nothing past a door** (AUTH-21). Any admitted caller uses every tool and
  names any workspace. `Caller.principal` is carried and never consulted.
- **The principal** (AUTH-17, `principal.Principal`) is `admin` (the token) or `oidc`, holding
  `subject`, `username` and `roles`. `Principal.admin` is true only for the token: an OIDC caller
  on `/mcp` holding one of `oidc.admin_roles` is not the admin there, because that list applies
  only on the admin door (AUTH-16).
- **The record is made by the first `open_session`.** `Workspaces.remember` is the only write that
  creates one (`store.change(..., create=True)`). It keeps `opened_by` as `{kind, username}`, not
  the `sub` and not the roles. Flows and files are written to `<data.dir>/workspaces/<name>/` with
  or without a record.
- **The record expires; the files do not.** A record lapses `workspace.ttl` seconds (a day by
  default) after its last write (WS-9). The flow library and the files on disk stay.
- **Auth off means no principal at all.** With no `auth.token` every door admits and no caller has
  a principal (AUTH-3), and OIDC cannot be on without the token (AUTH-46).
- **Doors and role lists today.** `/mcp` checks `oidc.roles` (AUTH-11); the admin UI and its API
  check `oidc.admin_roles` (AUTH-15); the Token door, which holds every `/browser` and `/flows`
  route, admits only the token and never a JWT (AUTH-6).
- **`tools/list` already varies by caller** in `mirror.HideMirrors` (SURF-15), and a hidden tool
  stays callable.
- **A background task's worker** is named only by what `clients.Carry` wrote at submission (WS-5).
  It carries the workspace's name, not the principal, and `clients.principal()` off a request is
  `None`.
- **Binding a secret is not a tool.** It is `write(secret=...)`, which goes through
  `secrets.perform_write`.
- **A flow step names a tool** (FLOW-6) and runs inside `run_flow`'s one call, so a role on a tool
  is a role on every step that names it.
- **`owner` is taken.** The admin API's workspace row already has `owner`, `"stdio"` or `"named"`
  (`http/admin/workspaces.py`), and the UI's name pill falls back to it (UI-25).
- **Names.** A workspace or session name matches `names.NAME`: letters, digits, `.`, `-` and `_`,
  64 characters at most. A Keycloak `sub` (a UUID) fits. A `preferred_username` that is an email
  address does not.

### The deployed role scheme

The admin-OIDC design records the gateway client's roles as `mcp` and `admin`, in a flat `roles`
claim. The role that admits a caller to `/mcp` is therefore one of every creator's roles, so "a
later caller must hold one", read literally, admits every caller that reached `/mcp`. Open 4.

### Who is calling (Claude Code docs, checked 2026-11-14)

- There is no client id. Subagents share the parent's connection, and the protocol carries no
  session id.
- The headers helper runs once per connection, with only the server's name and URL in its
  environment. `${VAR}` in a URL or header expands before any subagent exists.
- A `PreToolUse` hook gets `agent_id` and `agent_type` for a subagent's call and can rewrite its
  arguments. Whether `agent_id` holds for the subagent's whole life is not documented.
- A subagent's own inline MCP entry gets its own connection, so its own header or URL. That names
  the type, not the instance, and plugin-shipped agents ignore it.

So a request has three sources of identity, strongest first: the token's `sub`, a pinned name
(header or URL), and a name on the call.

## Rulings

1. **R14, the programme's** (Dr K, 2026-10-09): a workspace created by an OIDC caller takes that
   caller's roles; a later caller must hold one; the admin sees everything; roles per surface
   (`mcp`, `console`, `api`) and per tool (`execute_script`, `delete_flow`, secret binding), which
   also filter `tools/list`. Held by AUTH-50 to AUTH-54 and SURF-47.

2. **Who shares a session is decided by its name, not by the `sub`** (Dr K, 11-14; rulings 17 to
   19 of the multiplayer design). Two `sub`s that name the same session share it. A `sub` isn't
   tied to a session. The `sub` is the default name. Settles Open 1, 2 and 3 here.
3. **A workspace's roles live in its workspace config** (Dr K, 11-14: "then we could easily have a
   place for roles on the workspace"). The workspace config is a feature of its own, issue #161: a
   file in the root of the workspace's folder that the admin UI edits. Ownership is built on it.
   Settles where the roles live and how long a workspace keeps them (the second half of Open 5).

4. **A workspace's roles are written by the admin, in `workspace.yaml`** (Dr K, 11-18, the
   recommended option). Nothing claims a workspace automatically; a workspace with no roles is open
   to every admitted caller, as today. Retires R14's "takes the caller's roles". Settles Open 4
   and Open 5.
5. **Tool policy is the server's, and a workspace may only narrow it** (Dr K, 11-18). Settles
   Open 10's where, not its shape.
6. **The admin on `/mcp` is the token and any caller holding the admin roles** (Dr K, 11-18).
   Settles Open 7.
7. **A session made for a token subject is keyed by the subject and shown by its username**
   (Dr K, 11-18). Settles Open 2, and is built with #94 (WS-50).

### Where it was heading when deferred, 2026-11-18 (not rulings)

- **One `roles:` map of grants, not a list per surface** (Dr K: "There should just be 'roles' and
  then each one has some kind of grant construct ... roles can have arbitrary names and simply a
  defined set of actions it can do"). This replaces `oidc.roles`, `oidc.admin_roles` and the
  `api_roles` idea. The agent's sketch, not agreed (Dr K: "something is off here"):

  ```yaml
  roles:
    admin: {grants: ["*"]}
    user:  {grants: [mcp, read, browse, flows:run]}
    dev:   {grants: [mcp, api, read, browse, script, secrets, flows:run, flows:write]}
  # surfaces: mcp | api | console
  # groups: read, browse, script (execute_script AND assert: assert runs arbitrary JS too),
  #         secrets (write(secret=...)), flows:run (each step checked), flows:write
  ```

- **REST takes a JWT too,** so `api` grants mean something (Dr K: "recommendation is almost right").
- **`Sf-Role`, with `X-Role` as its alias, narrows** (Dr K: "if many roles are given the most
  permissive is default. then dropping a header to restrict for maybe like a subagent would be
  interesting"). The caller acts with the union of its token's roles; the header keeps a subset,
  and never adds a role the token does not hold. How it names the subset was not ruled.
- **Still open when picked up:** what a grant names (groups, exact tools or fixed levels); how a
  workspace lists its roles (a map narrowing grants, or a `workspace:` grant on the role); what
  happens to `oidc.roles` and `oidc.admin_roles`; per-step checks in flows; the refusal sentence.

### Dr K's leanings, 2026-11-14 (not rulings)

On how this meets #94, in his words: "I feel these two issues will work together and effect each
other. like two different subs in the same workspace would basically be a separate session; then
whoever was first would be the first/default session; maybe roles and sessions are somewhat linked
like the sub/role could be the session name by default if a name wasn't given."

- Two different `sub`s in one workspace are in effect two sessions.
- Whoever came first holds the default session.
- The `sub` or a role could be the session's name when none was given.

## Proposal *(the agent's, 2026-11-14; none of it is ruled)*

- **The workspace keeps the roles it took, and the `sub` that created it.** The `sub` costs nothing
  to keep and is what Open 1 and Open 2 turn on.
- **A role check happens at the edge, once per request,** where the workspace is named
  (`Caller.name`) and where a tool is called, and at submission for a call that becomes a task, as
  `Carry` already refuses there. The worker checks nothing.
- **A tool left out by role is refused when called**, with the same sentence on every surface, and
  a flow step is checked as the call it names (Open 9).
- **Nothing changes with auth off** (Open 6).

## Open

Rulings 2 and 3 have since settled 1, 2, 3 and the second half of 5. Their text stays for the
reasoning. Open 4 in plainer words: ruling 1 lets in a later caller that holds one of the
creator's roles, and every token that reaches `/mcp` holds the `mcp` role, so as written nobody is
kept out. With the roles listed in the workspace's config (ruling 3), the question becomes whether
that list is written by hand, copied from the creator when the workspace is made, or both.

Ordered by how much each changes what gets built. Each has the options and what they cost; a
recommendation is the agent's, marked as such.

1. **Does a different `sub` in a workspace get an `isolated` lane without asking?** Sharing a
   workspace's sign-ins across identities is the one place #66 and #94 could leak: in a shared
   lane, the second person is signed in as the first on every site the workspace has used.
   - *Isolated by default:* the lane has its own BiDi user context (WS-52), seeded from nothing, or
     from the workspace's site data (which hands over the first person's sign-ins anyway). Costs:
     isolated lanes become common, so the user-context path must be solid on Chrome and Firefox,
     and Open 2 of the multiplayer design (whose site data) has to be settled first.
   - *Shared by default, `isolated` on request:* today's behaviour within a workspace, and the leak
     stays.
   - *Recommended:* isolated by default for a `sub` other than the one that opened the browser,
     and such a lane does not save into the workspace's site data. Sharing is then a deliberate
     `isolated: false`.
2. **What is a session's default name?** Ruling 4 of the multiplayer design says the first session
   takes a generated name; Dr K's leaning says the `sub` or a role.
   - *The `sub`:* stable and unique, but a UUID in Keycloak, unreadable in the admin UI's switcher,
     and absent for the token, stdio and an open server.
   - *`preferred_username`:* readable, but it can change and may not match `names.NAME` (an email
     address has `@`), so it needs a mapping.
   - *A role:* a caller holds several, and two people holding the same role would land in one
     session, which undoes "two `sub`s are two sessions".
   - *Generated:* what ruling 4 says; tells you nothing about who is in it.
   - *Recommended:* key the session by `sub` and show `preferred_username` (or the generated name
     when there is no `sub`). The name a person sees and the key the server compares are then two
     things, which the multiplayer design has to allow.
3. **When a second `sub` names no session, does it get the default session or its own?** Ruling 4
   says the default; the leaning says its own. With Open 1 recommended, its own: the default
   session belongs to whoever opened it first.
4. **Which of the creator's roles count?** Read literally, every caller on `/mcp` holds `mcp`, so
   every workspace admits everyone.
   - *All of them:* simple, and admits everyone under the deployed scheme.
   - *All but the surface gates* (`oidc.roles`, `oidc.admin_roles`): no new setting; a creator
     whose only roles are gates leaves the workspace with none, which then needs a meaning (Open
     6).
   - *Only roles from a configured list,* such as `oidc.workspace_roles`: explicit, one more
     setting, and an empty list means ownership is off.
   - *Recommended:* a configured list, with an empty list meaning off, so turning #66 on is a
     deliberate act and the default is today's behaviour.
5. **What counts as creating a workspace, and how long it keeps its roles.** The record is made by
   the first `open_session` and expires after a day idle, but a caller can save flows and keep
   files under a name before anyone opens a browser, and they outlive the record.
   - *The first `open_session`, roles in the record:* no new storage. When the record expires,
     the next caller to open a browser takes the name, its flows and its files.
   - *The first write of any kind, roles stored beside the library on disk:* lasts as long as the
     files. Needs `data.dir` (FLOW-12) and a second place that holds workspace state.
   - *Recommended:* beside the library when `data.dir` is set, else in the record; the expiry
     takeover is the larger leak.
6. **A caller with no roles to compare: no token, the token, stdio.** With auth off nobody has a
   principal and OIDC cannot be on (AUTH-3, AUTH-46), so the rule never runs. What remains is a
   Redis record written while auth was on and read after it was turned off, a workspace the token
   holder created (the `admin` principal has no roles), and a workspace left with no roles by Open
   4.
   - *Recommended:* auth off checks nothing, whatever a record holds, and a workspace holding no
     roles is open to every admitted caller, as today.
7. **Who is "the admin" on `/mcp`?** Today only the token. An OIDC caller holding one of
   `oidc.admin_roles` is the admin in the UI but not on `/mcp`.
   - *Token only:* no change; a person's agent never sees others' workspaces.
   - *Also `oidc.admin_roles` on `/mcp`:* the same person is the admin everywhere. Under the
     deployed scheme Dr K's agent then sees every workspace, which is today's behaviour for
     everyone.
   - *Recommended:* also `oidc.admin_roles`, so "the admin sees everything" means one thing.
8. **What `console` and `api` name, and whether `api` takes a JWT.** `mcp` is `/mcp`, whose list
   is `oidc.roles` today.
   - *`console` is the admin UI and its API* (the Admin, Stream and Live doors), whose list is
     `oidc.admin_roles` today; or it is a new, lesser role that admits a non-admin to the UI to see
     only their workspaces, which needs a filtered list and every admin route checking ownership.
   - *`api` is the Token door's routes.* A role there needs the door to accept a JWT, which AUTH-6
     rules out today and the programme listed with E6 ("OIDC on `/browser/*`"). Without it, `api`
     stays token-only and has no roles.
   - *Recommended:* `console` is the admin UI with today's admin roles, and `api` takes a JWT,
     since a role list on a door that admits no JWT means nothing.
9. **Per-tool roles and flows.** A flow step calls a tool, so a role on `execute_script` is
   bypassed by a flow unless steps are checked.
   - *At run, per step:* authoritative; a refused step stops the run as a control refusal does
     (FLOW-32). Covers `global` flows and flows saved before a role changed.
   - *At save as well:* tells the author early, but is not enough alone.
   - *Recommended:* both, with the run's check the one that counts.
10. **How per-tool roles are declared.** Binding a secret is not a tool, so it needs a name.
    - *A map in the config file only*, like `secrets.entries` (CFG-5): readable; a second field
      with no environment spelling.
    - *A JSON object in every spelling*, like `session.capabilities` (CFG-7): works from a Helm
      value or an env var; awkward to write by hand.
    - *A flag on the capability row, role names from config:* the set of guarded tools is fixed in
      code, and an operator cannot guard another.
    - *Recommended:* `oidc.tool_roles` as a JSON object from tool name to roles (CFG-7's
      precedent), with `write:secret` as the name for binding a secret, and a tool not named open
      to every admitted caller.
11. **What a refused caller is told.** The name is unusable to them either way, so saying it is
    taken costs little; listing the roles would show what AUTH-19 hides.
    - *Recommended:* a 403 with one fixed sentence, "this workspace belongs to other roles: name
      another", the same over MCP and HTTP, naming no role. A tool refused by role says "this
      server does not let you call `<tool>`".
12. **Who may end, rename or delete a workspace or another's session?** Today any caller ends the
    workspace's browser and the admin ends any; nothing renames or deletes a workspace (WS-9).
    - *Recommended:* a caller ends its own session; ending another's, or all of them, is the
      admin's. No rename and no delete in the first build: a name is an address in pinned
      configs, and a workspace still ends by expiring.
13. **A role taken away later.** The workspace keeps the roles it took at creation; a caller is
    checked against its token's roles on each request. A creator who loses the workspace's role
    loses the workspace. Recommended as stated; say if not.
14. **The admin API's `owner` field.** It means `stdio` or `named`. Renaming it before ownership
    lands keeps the word free. Recommended.

15. **`X-Role`.** Dr K, 11-14: "i'm pretty sure there is an x-role that may apply here too". The
    well-known `X-` headers stay aliases of the `Sf-` ones (SURF-9). What a role header would mean
    is open: a caller choosing which of its roles to act under, a way to pass a role where no token
    can be sent, or nothing the server should trust. A header alone is a claim, not proof.

## Out of scope

- Several sessions in a workspace, lanes and control between agents: the multiplayer design.
- Per-secret roles. The leash (`allowed_urls`) stays the only per-secret rule.
- Who may read a signed link: it carries no identity (AUTH-23 to AUTH-27), and ownership changes only who is
  handed one.
- The `global` library: only the admin writes it, as today (FLOW-16).
