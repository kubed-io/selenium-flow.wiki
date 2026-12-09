# Plugin

The server ships its own guidance and serves it itself, so a client needs nothing but the server.
That material lives in one folder, `plugin/`, laid out as a Claude Code plugin: five skills that
teach an agent to drive the browser, build flows, sign in, use the admin page and deploy the server,
two prompts, and an agent that explores a site. The server serves it
with kubed-mcp's plugin layer, `mcp.add_plugin`, whose rules are quick-mcp's [plugins] and [skills]
areas; a row here that the plugin layer holds points at it. This area covers the folder and how it
ships, how the server adds it and the addresses it gets, the skills' own content and their checks, the
prompts' and the explorer's text, and what the server's instructions say about all of it.

## Use cases

- An agent connects to a bare server, reads `skill://selenium-flow/driving-a-browser/SKILL.md` and
  drives the browser as the skill says, with nothing installed on the client.
- A person asks an agent to move a flow into the shared library; the agent reads
  `skill://selenium-flow/using-the-admin-ui/SKILL.md` and guides them, or does it in its own browser
  once they agree.
- A person picks `repair_flow` after a failed flow run names it in its hint.
- A host that implements the Agents extension fetches the explorer and runs it as a subagent.
- A host that reads directory resources lists `skill://selenium-flow/driving-a-browser` and descends
  into `references`; a model behind a proxy reads
  `skill://selenium-flow/driving-a-browser/_index.md` instead.

## Neighbours

**PLG-1.** How MCP tools, resources and prompts are listed and hidden is in
[surfaces.md](surfaces.md) and is not restated here. How a plugin is read and served (its skills as
resources, the Skills extension, folders and indexes, commands as prompts, the agents extension,
prompts and agents as resources) is quick-mcp's, PLUG-1 to PLUG-76 in [plugins] and SKL-1 to SKL-23
in [skills]. `flows_here` is in [saved-flows.md](saved-flows.md).

## The `plugin/` folder

**PLG-2.** `plugin/` is at the repo root and holds:

| Path | What |
|---|---|
| `.claude-plugin/plugin.json` | the Claude plugin manifest |
| `skills/<skill>/` | one folder per skill (PLG-8): `SKILL.md` and `references/*.md` |
| `commands/*.md` | the prompts, one file each |
| `agents/*.md` | the agent definitions, one file each |

**PLG-3.** `plugin.json` holds a `name` (`selenium-flow`) and a one-sentence `description`, and
nothing else: no `version`, no `commands`. kubed-mcp reads it for the plugin's `name` and
`description` ([quick-mcp PLUG-10][plugins], PLUG-11), and since it declares no component paths, the
skills, the prompts and the agents are read from their conventional folders (PLUG-13). The prompts
are in `commands/` because that is the only folder Claude Code reads a plugin's commands from: a
copy of `plugin/` installed as a Claude Code plugin offers `build_flow` and `repair_flow` as
commands, and the server serves the same files as MCP prompts. The MCP rendering rules are
kubed-mcp's (PLUG-23 to PLUG-26); a local copy runs the files as Claude Code runs any command.
Claude Code lets the model run a command that has a description, and that is intended: no command
file carries `disable-model-invocation`. Each carries an `argument-hint` for the `/` menu
(`<task> <url> [name]`, `<flow> [step] [symptom]`), which the MCP prompt ignores (PLUG-23).

**PLG-4.** The wheel installs the folder as the package `kubed.selenium_flow.mcp.plugin`:
`pyproject.toml` maps that package to `plugin/`, and its package data matches `*`, `**/*` and
`.claude-plugin/*`. The third pattern ships `plugin.json`, which the first two skip as a dot folder.
A test holds that every file under `plugin/` is matched.

**PLG-5.** The Dockerfile copies the repo and installs the project, so the folder is in the image.
The image workflow's path filter lists `plugin/**`, so a change under it rebuilds the image.

**PLG-6.** `skill.plugin_path()` finds the folder: beside the module (`mcp/plugin/`) when that
directory exists, else `plugin/` at the repo root of a checkout. `skill.skills_path()` is its
`skills/` folder, for the tests that read the skills' files.

**PLG-7.** The plugin is read once, as it enters a set: the server adds its one plugin once, when
`add_plugin` runs during the build, and makes no other set ([quick-mcp PLUG-50][plugins],
PLUG-52). No build reads the disk ([quick-mcp PLUG-62][plugins]), so a file changed on disk is
served as it was until the process restarts. The server sets no view and no rewriter, so every
request that names no gateway prefix is served the plugin as read (PLUG-56); one that names a
prefix is PLG-74's. A plugin with no skill, no prompt or no agent is valid. A `plugin/` folder that
is missing is refused by kubed-mcp with a `PluginError` ([quick-mcp PLUG-8][plugins], PLUG-3), and
the boot stops with `selenium-flow: <message>` (RUN-5).

**PLG-74.** A request that names a gateway prefix ([quick-mcp GW-2][gateway]: the
`Sf-Resource-Prefix` or `X-MCP-Resource-Prefix` header, or `?prefix=`) is served the plugin from a
build made once per prefix and shared by every request that names it (GW-6). The prefix is written
into the `skill://`, `prompt://` and `agent://` addresses of the texts served, in the gateway's form
([quick-mcp GW-13][gateway]): under the prefix `sf+`, the target `sf`, a skill's address is
`skill://sf/selenium-flow/…`, and a prompt's or the agent's `sf+prompt://selenium-flow/…` and
`sf+agent://selenium-flow/…`; an older `sf+skill://` address is written in the new form. The texts
are each skill file, each prompt and agent file read as a resource (PLG-75), each folder's
`_index.md` and `_index.json`, a prompt as rendered, an argument's addresses included, and the
agent's instructions (GW-5, GW-7). A structured address stays plain: the `uri` fields of
`resources/list`, `skills/list`, `skills/get` and `resources/directory/read`, and the skills in the
agent's `_meta` (GW-8). kubed-mcp takes the prefix off an address a client sends (GW-4), so the
plain and the prefixed address both read, through `resources/read` and through kubed-mcp's
`read_resource`. How kubed-mcp's `list_resources` writes the prefix into its rows: [quick-mcp
DLV-6][delivery]. The instructions are written with the prefix, as served text is ([quick-mcp
DLV-11][delivery]); the `extension` and `local` paragraphs name no address for it to reach.
kubed-mcp writes the prefix into what the tools send too ([quick-mcp RES-14][resources], GW-10):
every served scheme, the plugin's and the four libraries' (SURF-49), in a tool result's text, a
`ResourceLink` a tool builds, and each tool's description. So a hint (`core/guidance.py`) names
`skill://sf/selenium-flow/…` in a result's text under `sf+`, and `sf+flow://flows/<name>` for a
flow; a result's `structured_content` stays plain, and so does an error's text, which is raised, not
a result. `show`, `keep_file` and `upload_file(file=)` take a prefixed address as the plain one
(`names.plain_uri`).

## The embedded skills

**PLG-8.** The plugin ships five skills, cut by who reads the guidance and when, each a folder under
`plugin/skills/` whose name is its frontmatter `name`: FastMCP refuses a skill whose folder is named
otherwise ([quick-mcp SKL-5][skills]), and the folder's name is the skill's segment in its URIs
(PLG-14).

| Skill | Reader and moment | References |
|---|---|---|
| `driving-a-browser`, the entry point | any agent with a browser task, mid-task | `READING_PAGES`, `INTERACTION`, `WORKSPACES`, `CONTROL`, `FILES`, `TROUBLESHOOTING`, `RESOURCES` |
| `building-flows` | an agent saving, running or repairing a flow | `FLOWS` |
| `signing-in` | an agent at a sign-in | `SECRETS`, `SITE_DATA` |
| `using-the-admin-ui` | a person asking about the admin page, or an agent asked to do admin work | `ADMIN_UI`, `ADMIN_SIGN_IN`, `WORKSPACE_CONFIG`, `LIVE_VIEW`, `AGENT_AS_ADMIN` |
| `deploying-the-server` | an operator | `CONFIGURATION` |

A reference's file name is unique across the five, so a page's name says which skill ships it
(PLG-29).

**PLG-9.** The skills ship in the wheel, so they describe the version of the server that serves
them. They teach what the tool list does not: when to extract and when to screenshot, how to name
a workspace, what a timeout on a good selector means, how to write a flow, how a secret is typed,
what the admin page does. Each `SKILL.md` is short and tabular: one line on what the skill covers, a
table of when to read which reference by its path from the skill's root (`references/FLOWS.md`),
and a line naming a sibling skill by name (PLG-76) where a task crosses over. The references hold
the substance, and a fact lives in one of them. `driving-a-browser`'s `SKILL.md` also holds the
rules and the tool table (PLG-11) and names the four other skills.

**PLG-10.** Each `SKILL.md` has a `name` of 1 to 64 lowercase letters, digits and hyphens, a
`description` of 1 to 1024 characters that opens `Use when` and says only when to use the skill,
and is 10 to 40 lines long, frontmatter included (the entry point, with its tool table, up to
100). Every `references/*.md` file is linked from its own `SKILL.md`, every path a skill names
resolves against its root, and every skill it names is one of the five.

**PLG-11.** The skills stay in step with the code through tests, each of which fails when they part:

- `driving-a-browser/SKILL.md` has a table row for every tool the server lists (kubed-mcp's two
  resource tools excepted), and its `RESOURCES.md` one for every resource and template (`ui://` and
  `skill://` excepted);
- every `selector=` and `to=` literal in the skills' pages, README.md and AGENTS.md is one that
  `core.browser.locator` accepts;
- the control-notice phrases `CONTROL.md` quotes, two of them whole, are the sentences in
  `live.control`;
- every page and anchor a failed run's hint can name is a shipped page and a heading in it;
- every `skill://selenium-flow/…` address reads: those the server computes (the entry point, and
  every page a pointer can name), those named in README.md, AGENTS.md, CONTRIBUTING.md, the golden
  files and the plugin's fenced examples, and every path a skill names, resolved against its root;
- PLG-76 holds: no skill, agent or prompt file has `skill://` outside fenced code; every file name
  in a skill is `SKILL.md` or one of its `references/`; every skill a cross-reference names is one
  of the five, and every row it quotes is whole phrases of a first-column cell, and every section an
  italic, in that skill's `SKILL.md`; every file the explorer or a prompt names is named with its
  skill and is there, with the section it names as a `## ` heading of that file; every skill an
  agent's body names is in its `skills:`.

**PLG-76.** The plugin's files name a skill or a skill's file by name or path, never by
`skill://` address:

- Inside a skill, every file, `SKILL.md` included, names the skill's other files by their path from
  the skill's root, in backticks: `references/SECRETS.md`, from `SKILL.md` and from
  `references/SITE_DATA.md` alike. No file gives a bare file name (`SECRETS.md`) or a path from its
  own folder; the one exception is the name `SKILL.md` alone.
- A skill names another skill by name only, in one of three forms: ``the `signing-in` skill``,
  which may end `'s`; ``the `signing-in` skill, row "Staying signed in across browsers"``, whose
  quoted words are one or more whole phrases of a first-column cell of a table in that skill's
  `SKILL.md`: from the cell's start or after a comma or semicolon, to its end or before a comma, a
  semicolon or a parenthesis; and ``the `deploying-the-server` skill, *Secrets on the server*``,
  whose italic section is in that skill's `SKILL.md`. A fact one skill needs from another is
  restated briefly where it is needed, or moved.
- The explorer and the prompts name a skill the same way. They name a file in another skill only
  together with that skill, as `` `FLOWS.md` in the `building-flows` skill ``, optionally after a
  section that is a `## ` heading of that file:
  `` *When a flow fails* in `FLOWS.md` in the `building-flows` skill ``.
- No skill, agent or prompt file has `skill://` outside a fenced code block. A fence quotes text as
  the server sends it, such as the failed run's hint in `FLOWS.md`, whose `read` is absolute
  because `guidance.pointer` makes it so.
- Every skill an agent's body names is in its `skills:`, so `agents/get` resolves its address
  (PLG-40).

Where a skill lives is the client's to know (PLG-58), and for an agent `_meta` carries it
(PLG-40). PLG-11's tests hold the rules on names and addresses: every file name in a skill is a
path from its root, every file, row and section a form names is there, no `skill://` is outside a
fence, and every skill an agent's body names is in its `skills:`.

## The skill as resources

**PLG-13.** `server.py` serves the folder with `mcp.add_plugin(skill.plugin_path())`, with no
namespace, and keeps the `Plugin` it returns as `server.plugin`; the `config=` line names its
`plugin.skills`, or `none`. The plugin is always added: there is no setting that turns it off.
Loading, validating and serving the skills is kubed-mcp's ([quick-mcp PLUG-19][plugins], PLUG-20;
[quick-mcp SKL-5][skills]).

**PLG-14.** The namespace is the server's name, `selenium-flow` ([quick-mcp PLUG-15][plugins],
PLUG-16), so every address of a skill starts `skill://selenium-flow/<name>`. The prompts and the
agent are under the same namespace, at `prompt://selenium-flow/…` and `agent://selenium-flow/…`
(PLG-75). A skill's addresses are:

- `skill://selenium-flow/<name>/SKILL.md`, the skill's one listed row, five in all (listed as SURF-16 says);
- one URI per file under the folder, such as
  `skill://selenium-flow/building-flows/references/FLOWS.md`;
- `skill://selenium-flow/<name>/_manifest`;
- the folders, `skill://selenium-flow/<name>` and `skill://selenium-flow/<name>/references`, with
  an `_index.md` and an `_index.json` beside each.

`skill://selenium-flow` alone is no folder. The single skill's old addresses,
`skill://selenium-flow/selenium-flow/…`, read nothing: nothing redirects them. What is listed and
what only reads is [quick-mcp SKL-8][skills] to SKL-11. A skill names its own files by their path
from its root (PLG-76), which the client resolves against `skill://selenium-flow/<name>`. The
server serves each file as written, so any change to a file's text belongs in the skill before it
is served, never in the read.

**PLG-15.** How a file is served: [quick-mcp SKL-9][skills].

**PLG-16.** The plugin is always served. A skill that does not load ([quick-mcp PLUG-20][plugins])
leaves the server with no skill resources and no Skills extension, while the prompts and the agents
are still served (PLUG-21, PLUG-27). The instructions' pointer (PLG-58), a failed run's `read` (PLG-29) and
`workspace://current`'s `guidance` (PLG-60) are given whatever loaded.

## The Skills extension

**PLG-17.** The Skills extension, its declaration and its legacy `initialize` advert:
[quick-mcp SKL-20][skills], SKL-22.

**PLG-18.** What makes a skill valid, and what an invalid one does: [quick-mcp SKL-5][skills],
PLUG-20. A test loads the packaged skill with FastMCP's `Skill.from_directory`, so an edit that
breaks it fails CI.

**PLG-19.** Each skill's entry: [quick-mcp SKL-23][skills].

**PLG-20.** Digests and sizes: [quick-mcp SKL-9][skills], SKL-23.

**PLG-21.** `skills/list` and `skills/get`: [quick-mcp SKL-23][skills].

**PLG-22.** The server sets no list page size, so under `extension` the five entries come in one
page; under `mcp` and `local`, `skills/list` lists none (SURF-16). Paging and caching:
[quick-mcp SKL-23][skills].

**PLG-61.** The Skills extension and the folders are kubed-mcp's (`kubed.mcp.skills`;
[quick-mcp SKL-13][skills], SKL-20), and the server holds no module of its own for them.
`mcp/skill.py` only says where the plugin folder sits (PLG-6).

## The skill's folders

**PLG-64.** Folders as directory resources: [quick-mcp SKL-11][skills].

**PLG-65.** `resources/directory/read` and a folder's children: [quick-mcp SKL-12][skills], SKL-14.

**PLG-66.** Its refusals: [quick-mcp SKL-14][skills], SKL-16. A `skill://` address sent to
`resources/read`, kubed-mcp's `read_resource`, `skills/get` or `resources/directory/read` has its
empty and `.` segments dropped and each `..` resolved against the segment before it; a `..` with
none before it reads nothing, and a trailing `/` is kept, so it misses. An address holding `%2F`,
in either case, reads nothing, through all of them alike ([quick-mcp GW-4][gateway]).

**PLG-67.** The index files and the reserved names: [quick-mcp SKL-15][skills], SKL-6, SKL-7.

**PLG-68.** A file's description: [quick-mcp SKL-10][skills].

**PLG-69.** A folder serves no content: [quick-mcp SKL-18][skills]. `show` answers a folder URI with
`FolderNotFound`'s `miss`, the hint that names the folder's index. kubed-mcp's `read_resource`
answers it as `resources/read` does (SURF-17), which names the index too.

**PLG-70.** `_manifest` beside the indexes: [quick-mcp SKL-17][skills].

## The prompts

**PLG-23.** Every `plugin/commands/*.md` file is served as an MCP prompt named by its file name
without `.md` ([quick-mcp PLUG-21][plugins], PLUG-22), unprefixed, as the plugin is the server's own
(PLUG-17): `build_flow` and `repair_flow` are shipped. Prompts are listed as
[surfaces.md](surfaces.md) says (SURF-16).

**PLG-24.** A prompt file's format: [quick-mcp PLUG-23][plugins].

**PLG-25.** Placeholders: [quick-mcp PLUG-24][plugins].

**PLG-26.** When a prompt file is skipped: [quick-mcp PLUG-25][plugins]. `add_plugin` skips a broken
file without failing, so a test loads every shipped prompt strictly with `load_prompt`.

**PLG-27.** Rendering: [quick-mcp PLUG-26][plugins].

**PLG-28.** `repair_flow`'s `flow` argument completes from the flow names the caller can read, from
the flow catalogue `flow://flows/_index.md` lists (SURF-25).

**PLG-29.** A failed flow run's hint names `repair_flow` with its `flow` and `step`. Over MCP a
person picks it, since the server offers no tool that fetches a prompt; where the plugin is
installed as Claude Code commands, the model may run it itself (PLG-3). `building-flows` says
both. The hint also carries a `read` URI of a reference page and a `section` beside it: `FLOWS.md`
in `building-flows` for a failed step it can explain, and `TROUBLESHOOTING.md` in
`driving-a-browser` for any other.

**PLG-75.** Each prompt file also reads as a resource, at `prompt://selenium-flow/<file>`, and each
agent file at `agent://selenium-flow/<file>`: `build_flow.md`, `repair_flow.md` and `explorer.md`.
A file is served as its bytes, frontmatter included, as `text/markdown`, except that under a gateway
prefix its addresses carry the prefix (PLG-74). `prompt://selenium-flow` and
`agent://selenium-flow` are folders, with an `_index.json` and an `_index.md` beside each and
answered by `resources/directory/read`. A prompt's index row carries `_meta["io.kubed/prompt"]` with
its name, its arguments and its `argument-hint`, and the agent's carries `_meta["io.kubed/agent"]`
([quick-mcp PLUG-66][plugins] to PLUG-70). By default none of them is listed, as a resource, a
template or in `list_resources`, and the server sets no listing of its own; a request whose listing
input names `prompts` or `agents` sees that kind's files listed, never a folder or an index
(PLUG-67; [quick-mcp DLV-8][delivery]). Every file and index reads by its URI, through
`resources/read` and `read_resource`; a folder reads only through `resources/directory/read`, and
`resources/read` of it misses with `INVALID_PARAMS`, naming its `_index.md`. They are not scrubbed
(SEC-56), and `show` has no view for them. Both schemes are kubed-mcp's alone (PLUG-72).

## The agents extension

**PLG-30.** The explorer is served through the agents extension whenever the plugin is, which is
always: once a server has a plugin it declares the extension, whatever the folder holds
([quick-mcp PLUG-27][plugins]). An empty `agents/` folder gives an empty `agents/list`.

**PLG-31.** The extension's declaration and methods: [quick-mcp PLUG-27][plugins].

**PLG-32.** An agent is a definition the host runs, never a prompt or a tool, and its file also
reads as a resource (PLG-75): [quick-mcp PLUG-28][plugins], PLUG-66.

**PLG-33.** Which agent files are read, and which are skipped: [quick-mcp PLUG-28][plugins],
PLUG-29.

**PLG-34.** Two agents with one name: [quick-mcp PLUG-18][plugins].

**PLG-35.** The frontmatter split: [quick-mcp PLUG-23][plugins].

**PLG-36.** `agents/list`'s cards: [quick-mcp PLUG-30][plugins].

**PLG-37.** `agents/get`'s result: [quick-mcp PLUG-31][plugins].

**PLG-38.** `modelRoutingHint` from `model`: [quick-mcp PLUG-32][plugins].

**PLG-39.** Why `tools` is empty: [quick-mcp PLUG-31][plugins].

**PLG-40.** `_meta["io.kubed/agent"]` and its `skills`: [quick-mcp PLUG-33][plugins].

**PLG-41.** An agent's instructions are its body as written ([quick-mcp PLUG-34][plugins]). A
shipped agent names each skill by its name and lists it in its `skills:`, so `_meta` carries the
address (PLG-40, PLG-76).

**PLG-42.** Paging, an unknown name and the result envelope: [quick-mcp PLUG-30][plugins], PLUG-31.

## The explorer agent

**PLG-44.** `plugin/agents/explorer.md` is the one shipped agent. It explores a website for a main
agent, in that agent's workspace and in a session of its own (WS-82), and hands back a short
report. The main agent keeps its own browser meanwhile. Its habit is to try a
saved flow before driving by hand, and to save a flow for what will recur.

**PLG-45.** Its frontmatter holds `name: explorer`; a `description` written for the main agent,
saying that the explorer works in a session of its own, which the hand-off may name, so the main
agent keeps using its own browser; that it starts with no sign-ins of its own; that it needs the
question, the start URL and the values a flow needs, and that it changes nothing on a site unless
the hand-off names the exact step; `model: sonnet`, which routes as `medium`; `maxTurns: 40`;
`skills: [driving-a-browser, building-flows, signing-in]`, which `agents/get` resolves to the three
`skill://selenium-flow/<name>/SKILL.md` addresses (PLG-40); and a `tools` list.

**PLG-46.** *(proposed: fourteen tools, without `await_control`)* The `tools` list names fifteen registered tools: `open_session`, `navigate`, `extract`,
`outline`, `screenshot`, `interact`, `write`, `press_key`, `frame`, `dialog`, `await_control`,
`run_flow`, `save_flow`, `execute_script` and `end_browser`; and the host's resource reader,
`ReadMcpResourceTool` and `ToolSearch` (Claude Code's names), without which a Claude Code subagent
reads no resource, `skill://` included. It uses no host-qualified name (`mcp__…`). It leaves out
`delete_flow`, `resize`, `save_site_data`, `upload_file`, `drag`, `print`, `keep_file`, `show`,
`assert` and `network_body`.

**PLG-47.** The body tells the explorer to read the `driving-a-browser` skill before any browser
call, `FLOWS.md` in the `building-flows` skill before its first `save_flow`, and `SECRETS.md` in the
`signing-in` skill only when the hand-off names a sign-in, each named so (PLG-76), following the
body where they differ; never to open the admin page; to work in the session the hand-off names, or
`explorer` when it names none, opening it with `open_session(session=…)` and passing that `session`
on every call, since a subagent that leaves it out acts in the main agent's session (WS-83); when
the hand-off says to share the main agent's session, to work in it, opening it with no other option
so that it joins (WS-85), and never to end its browser; on `that session is held by another caller`
(WS-84), to try once more with `-2` added to the name, report the name it used, and stop if that is
refused too; to read that session's state at `session://<name>/…`, never `workspace://…`, which is
the main agent's; to sign in through flows, since a new session starts with no site data; to call `await_control` once on
a refusal that names it and stop if a person still holds the browser *(proposed: to read the address
a refusal names once, with `?wait=`, and stop if a person still holds the browser)*; on a connection pinned to one
session, to stop at the first refusal saying the connection is pinned to another session and report
under *Couldn't* that it cannot work in a session of its own, never dropping `session`, which would
drive the main agent's browser; and to end its own session's browser when it reports.

**PLG-48.** Where a result or its session's context (`session://<name>`) carries `flows_here`, the explorer applies the
skill's rule to the step in hand before driving by hand. It runs a flow only with values the main agent
gave it or the page shows, never because a flow is hinted, and counts a flow that changes the site as
that change.

**PLG-49.** The explorer saves a flow for a sequence that will plainly recur, with `sites` and
`paths` set so that `flows_here` offers it. Before each save it reads `flow://flows/_index.md`, and
a name listed there, in the workspace or the shared library, is taken unless it saved that flow in
this run. The server does not enforce this: `save_flow` replaces without asking.

**PLG-50.** The explorer takes no step that changes the site (an order, a message, a deletion, a form
submit, a search or a login included) unless the hand-off names it, and then once. A second time, or
a step not named, goes in its report with the step it would have taken. When unsure it treats a step
as one that changes the site.

**PLG-51.** The explorer stops when the question is answered, when something it was not given blocks
it, when the next step is unnamed and would change the site, when a person still holds the browser
after one `await_control` *(proposed: after one wait read, `?wait=`)*, or at 40 turns. By about turn 35 it writes its report.

**PLG-52.** The report is Markdown of about 200 words under five headings in this order: Found, Flows
used, Flows saved, Couldn't and Browser. Browser is an origin, a path and a hash route, with no query
string. The report holds no page text beyond the answer and no inline screenshot.

**PLG-53.** Every tool name the explorer's text quotes and the server lists is in its `tools`;
every URI its body names is a listed resource or template; every skill it names is shipped and in
its `skills:`. Tests hold all three.

## A client that does not know the extensions

**PLG-54.** Every client reads the skills as resources, with no extension in play: each `SKILL.md`
from `resources/list`, as it lists them for the request (SURF-16), and its other files by the
paths `SKILL.md` names, resolved against the skill's root (PLG-76), those
`skill://selenium-flow/<name>/_manifest` lists or a folder's `_index.md` and `_index.json` name
(PLG-14; [quick-mcp SKL-9][skills], SKL-15). The prompts and the agent read the same way, at their
`prompt://` and `agent://` addresses or from their folders' `_index.md` and `_index.json`
(PLG-75).

**PLG-55.** A request resolved resources off (SURF-13) gets kubed-mcp's `list_resources` and
`read_resource` ([quick-mcp DLV-6][delivery]). They list the five `skill://` rows among the
server's, as `resources/list` lists them for the request (SURF-16), and read every `skill://` URI,
and the prompt and agent files (PLG-75) (SURF-15).

**PLG-56.** A client lists the prompts with `prompts/list` and renders one with `prompts/get`. A
client that reads resources also reads each prompt's file (PLG-75).

**PLG-57.** A client finds the agents through `agents/list` and `agents/get`, or reads their files
at `agent://selenium-flow/…` (PLG-75), which no listing names unless a request asks for them. A
client that does neither never sees an agent ([quick-mcp PLUG-71][plugins]).

## What the instructions say

**PLG-58.** See PROT-28 and PROT-31: the server's instructions end with a pointer to the entry
point, `driving-a-browser`. Under `mcp` the pointer names the entry point by its URI,
`skill://selenium-flow/driving-a-browser/SKILL.md`, gives `skill://selenium-flow/<name>/SKILL.md` as
where every skill reads, and says that a skill's paths are from that folder, with `FLOWS.md` in
`building-flows` as its one example. Under `extension` and `local` it names the entry point by name
(PROT-29). It sends a reader to no other skill. The listing carries each one's description. They
mention nothing else from this area.

**PLG-59.** See PROT-29 and PROT-30: the pointer's wording follows the request's resolved
resources and Via, chosen on each handshake.

**PLG-60.** `workspace://current` carries a `guidance` URI for `driving-a-browser`'s `WORKSPACES.md`
reference page. A refused `open_session` names its `TROUBLESHOOTING.md`.

## Managing a workspace

**PLG-62.** `using-the-admin-ui`'s `WORKSPACE_CONFIG.md` covers managing a workspace, which an agent
follows when a person wants its config changed. It says that only an admin changes the config, and
an agent never can. It gives three ways to guide the person, in this order:
- the link in `config_url`, to open the admin UI's Config tab;
- the path of `workspace.yaml` to edit by hand when there is no admin UI, as on stdio;
- driving the admin UI with selenium-flow itself, signed in with the admin token held as a secret.

Each way comes with the new YAML in a block that is ready to paste. An invalid config refuses every
call an agent makes, so `driving-a-browser` routes that refusal to the `using-the-admin-ui` skill's
"an invalid config" row, from its table and from `references/TROUBLESHOOTING.md`.

**PLG-63.** `building-flows`' `FLOWS.md` says to tag a flow with tags already in use, read from
`workspace://current/tags`, and to make up a new tag only when none fits.

[plugins]: https://github.com/kubed-io/quick-mcp/wiki/plugins
[gateway]: https://github.com/kubed-io/quick-mcp/wiki/gateway
[skills]: https://github.com/kubed-io/quick-mcp/wiki/skills
[delivery]: https://github.com/kubed-io/quick-mcp/wiki/delivery
[resources]: https://github.com/kubed-io/quick-mcp/wiki/resources

## Admin work

**PLG-71.** `using-the-admin-ui` is for a person asking about the admin page and for an agent asked
to do admin work. Its pages say what the page's tabs and confirms do, its hash routes and the admin
HTTP routes for a person holding the token, how a person signs in with the token or OIDC, a
workspace's config, and the person's side of the live view. Moving a flow into or out of the shared
library is its `ADMIN_UI.md`, and `FLOWS.md` sends a reader there through the `using-the-admin-ui`
skill's row for it.

**PLG-72.** An agent does admin work only through its own browser, in a session of its own, `admin-ui`, never `admin`, which is the server token's own session name
(WS-82), signed in with the server's token held as a secret, or with an issuer account holding an
admin role. `AGENT_AS_ADMIN.md` states the rules: ask the person first and show them the change; never
`save_site_data` on the admin page, which would keep the token; never `execute_script` there; never
take control in Live; a destructive action only on a target the person named, with its confirm
clicked; stay out of other workspaces' site data and network detail, which the page does not scrub.
It says what nobody can do from the page: change a secret or a server setting, or reach an admin
page over stdio. Storing the token as a secret and the OIDC settings are `deploying-the-server`'s
`CONFIGURATION.md`.

**PLG-73.** `build_flow` names the `building-flows` skill, and `SECRETS.md` in the `signing-in`
skill at its secret step. `repair_flow` names *When a flow fails* in `FLOWS.md` in the
`building-flows` skill, and `TROUBLESHOOTING.md` in the `driving-a-browser` skill for an error that
is not about a locator (PLG-76).
