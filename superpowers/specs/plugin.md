# Plugin

The server ships its own guidance and serves it itself, so a client needs nothing but the server.
That material lives in one folder, `plugin/`, laid out as a Claude Code plugin: a skill that
teaches an agent to drive the browser, two prompts, and an agent that explores a
site. This area covers the folder and how it ships, the three ways the server serves it (the skill
as resources, the Skills extension, the Agents extension), the skill's folders, the prompts, the
explorer agent, and what the server's instructions say about all of it.

## Use cases

- An agent connects to a bare server, reads `skill://selenium-flow/SKILL.md` and drives the browser
  as the skill says, with nothing installed on the client.
- A person picks `repair_flow` after a failed flow run names it in its hint.
- A host that implements the Agents extension fetches the explorer and runs it as a subagent.
- A host that reads directory resources lists `skill://selenium-flow` and descends into
  `references`; a model behind a proxy reads `skill://selenium-flow/_index.md` instead.
- An operator switches the skill off and the server serves the tools alone.

## Neighbours

**PLG-1.** How MCP tools, resources and prompts are listed and hidden is in
[surfaces.md](surfaces.md) and is not restated here. The `mcp.skill` setting is in
[config.md](config.md). `flows_here` is in [saved-flows.md](saved-flows.md).

## The `plugin/` folder

**PLG-2.** `plugin/` is at the repo root and holds:

| Path | What |
|---|---|
| `.claude-plugin/plugin.json` | the Claude plugin manifest |
| `skills/selenium-flow/` | the skill: `SKILL.md` and `references/*.md` |
| `commands/*.md` | the prompts, one file each |
| `agents/*.md` | the agent definitions, one file each |

**PLG-3.** `plugin.json` holds a `name` (`selenium-flow`) and a one-sentence `description`, and
nothing else: no `version`, no `commands`. The server does not read it. The prompts are in
`commands/` because that is the only folder Claude Code reads a plugin's commands from: a copy of
`plugin/` installed as a Claude Code plugin offers `build_flow` and `repair_flow` as commands, and
the server serves the same files as MCP prompts. The rendering rules below (PLG-24 to PLG-27) are
the server's; a local copy runs the files as Claude Code runs any command. Claude Code lets the
model run a command that has a description, and that is intended: no command file carries
`disable-model-invocation`. Each carries an `argument-hint` for the `/` menu
(`<task> <url> [name]`, `<flow> [step] [symptom]`), which the server ignores.

**PLG-4.** The wheel installs the folder as the package `kubed.selenium_flow.mcp.plugin`:
`pyproject.toml` maps that package to `plugin/`, and its package data matches `*`, `**/*` and
`.claude-plugin/*`. The third pattern ships `plugin.json`, which the first two skip as a dot folder.
A test holds that every file under `plugin/` is matched.

**PLG-5.** The Dockerfile copies the repo and installs the project, so the folder is in the image.
The image workflow's path filter lists `plugin/**`, so a change under it rebuilds the image.

**PLG-6.** `skill.py`, `prompts.py` and `agents.py` each find their folder the same way, through
`skill.plugin_folder`: beside the module (`mcp/plugin/`) when that directory exists, else `plugin/`
at the repo root of a checkout. The test is for `plugin/` and not `agents/`, so a wheel with
`plugin/` and no `agents/` has no agents and never falls back to a `plugin/agents` elsewhere.

**PLG-7.** A missing folder is not an error: no skill, no prompts or no agents is a valid state and
the server starts. The folders are read once, when the server is built, so a file changed on disk is
served as it was until the process restarts.

## The embedded skill

**PLG-8.** The skill is `plugin/skills/selenium-flow/`. Its folder's name and its frontmatter `name`
are the same, `selenium-flow`: FastMCP refuses a skill whose folder is named otherwise (PLG-18).

**PLG-9.** The skill ships in the wheel, so it describes the version of the server that serves it. It
teaches what the tool list does not: when to extract and when to screenshot, how to name a
workspace, what a timeout on a good selector means, how to write a flow. `SKILL.md` holds the rules
and an index; one reference page per topic holds the rest.

**PLG-10.** `SKILL.md` has a `name` of 1 to 64 lowercase letters, digits and hyphens, a `description`
of 1 to 1024 characters that says when to use the skill, and a body under 500 lines. Every
`references/*.md` file is linked from `SKILL.md`, and every link resolves.

**PLG-11.** The skill stays in step with the code through tests, each of which fails when they part:

- `SKILL.md` has a table row for every tool the server lists (the two mirror tools excepted) and
  for every resource and template (`ui://` and `skill://` excepted);
- every `selector=` and `to=` literal in the skill's pages, README.md and AGENTS.md is one that
  `core.browser.locator` accepts;
- the control-notice phrases the skill quotes, two of them whole, are the sentences in `live.control`;
- every page and anchor a failed run's hint can name is a shipped page and a heading in it.

## The skill as resources

**PLG-13.** `skill.load` reads the skill folder with FastMCP's `Skill.from_directory`, leaves out
the files with an index's name (PLG-67), and returns a `SkillCatalogProvider` over that one skill
whose listing names its `SKILL.md` alone, and which knows the skill's folders (PLG-64). It returns
nothing when `SKILL.md` is missing, with a warning, or when the skill is not valid, with an error
(PLG-18); the server then starts without the skill. The skill is FastMCP's supported
`fastmcp.skills` API from 4.2, so `fastmcp` is `>=4.2,<5`.

**PLG-14.** The URIs are `skill://selenium-flow/SKILL.md`, one per file under the folder
(`skill://selenium-flow/references/FLOWS.md`), `skill://selenium-flow/_manifest`, the file list
as FastMCP builds it, one directory resource per folder (`skill://selenium-flow`,
`skill://selenium-flow/references`; PLG-64) and the two index files beside each folder
(`skill://selenium-flow/references/_index.md`; PLG-67). A listing names entry points, never
sub-files, as a locally installed skill does:

- `resources/list` shows one `skill://` row, `skill://selenium-flow/SKILL.md`, with the skill's
  description;
- `_manifest`, the folders, the index files and every other file are not listed, as resources or as
  a template. A file is read by its exact URI and a folder with `resources/directory/read`
  (PLG-65). A reader finds them through the `skill://` links in `SKILL.md`, in `_manifest` or in a
  folder's index;
- each file is read with its own media type (PLG-15).

`SKILL.md` names its files as `skill://` URIs, and that form is kept: the server serves each file
as written, so any change to a file's text belongs in the skill before it is served, never in the
read, and the digests hold (PLG-20). FastMCP's `Client` (`list_skills`, `get_skill`, `read_skill`,
which verifies every file) works against these URIs. There is no library segment.

**PLG-15.** A file is served as FastMCP reads it: the bytes on disk, as UTF-8 text for a `text/*`
media type and as a blob for any other, or for a `text/*` file that is not UTF-8. A `.md` file is
`text/markdown` text with its frontmatter kept, and a `\r\n` file is served with its `\r\n`.

**PLG-16.** `mcp.skill` off, or a skill that did not load, leaves the server with no skill resources, no
Skills extension and no agents (PLG-30). Every later check of "is the skill served" reads that.

## The Skills extension

**PLG-17.** The server declares `io.modelcontextprotocol/skills` with the value
`{"directoryRead": true}`. The extension is a subclass of FastMCP's `SkillsExtension`, put in place
of the one FastMCP's provider brings. It binds `skills/list` and `skills/get` for every protocol
version, where FastMCP's bind them for the modern versions only, and adds
`resources/directory/read` (PLG-65). They are JSON-RPC methods beside `resources/list`, not tools.
FastMCP declares the extension on `server/discover`; a middleware adds it to `initialize`, which
FastMCP leaves without it. The methods answer any caller.

**PLG-18.** The skill is served only when it is a valid Agent Skill, as FastMCP's
`Skill.from_directory` checks one: a `SKILL.md` with YAML frontmatter, a `name` of lowercase
letters, digits and hyphens equal to the folder's name, a `description` of 1 to 1024 characters,
the types FastMCP allows for its other keys, no symlink or special file, at most 512 files and
16 MiB. An invalid skill is not served at all, as resources or through the extension: an error names
the reason and the server starts without the skill (PLG-16). A test loads the packaged skill this
way, so an edit that breaks it fails CI.

**PLG-19.** The entry is FastMCP's, built from the skill's manifest: `uri`
(`skill://selenium-flow/SKILL.md`), `frontmatter` (the header as FastMCP parses it) and
`resources`: every file of the skill, `SKILL.md` included, each as `uri`, `digest` (`sha256:<hex>`)
and `size`. A file with an index's name is not part of the skill (PLG-67), so the entry never names
it. FastMCP offers the entry only while every file it names reads, for this caller, as the file it
lists.

**PLG-20.** A resource's `digest` and `size` are those of the bytes on disk, which are the bytes
`resources/read` serves (PLG-15), so the entry and `_manifest` agree.

**PLG-21.** `skills/list` returns `{"resultType": "complete", "ttlMs": 0, "cacheScope": "private",
"skills": [entry]}`, and `skills/get` the same envelope with `skill`. `skills/get` takes a required
`uri`, which must be the entry's `SKILL.md` URI: any other, the `_manifest` URI included, fails with
`-32602` and `Unknown skill URI: <uri>`.

**PLG-22.** `skills/list` pages as FastMCP pages every list. The server sets no list page size, so
the one entry comes in one page and a `cursor` is ignored. Each result is built for its request, so
one caller's edit changes nothing for the next.

**PLG-61.** The extension subclass is in `mcp/skill_extension.py`, apart from `skill.py`, and holds
only what FastMCP's lacks: the setting, both methods for every protocol version, and
`resources/directory/read`. Folders are in `mcp/directories.py`, which knows no scheme: the skill's
provider hands it the folders, and the extension binds its `resources/directory/read`.

## The skill's folders

**PLG-64.** Every folder of the skill is a directory resource: the root, `skill://selenium-flow`,
and each folder under it, such as `skill://selenium-flow/references`. Its URI has no trailing
slash, its `mimeType` is `inode/directory`, its `name` is the skill's name with the folder's path
(`selenium-flow/references`), and its description says which skill it is a folder of. The folders
are those the skill's files sit in, at any depth, so a directory with no file under it is no folder.
No folder is listed (PLG-14).

**PLG-65.** `resources/directory/read` takes a required, non-empty `uri` and an optional `cursor`.
It returns `{"resources": [...]}`, the folder's direct children sorted by URI, with `nextCursor`
while more remain. A page holds at most 100 children. A file child is the `Resource` object
`resources/list` shows for a resource, `SKILL.md`'s being its listed row; a folder child is that
folder's directory resource (PLG-64), not its contents. `_manifest` and the index files are the
server's, not the folder's, and are never children.

**PLG-66.** A `uri` that names no folder, a file's and a folder's with a trailing slash included,
fails with `-32602` and `Directory not found`. A `cursor` is the decimal offset of a child, from 1
to one less than the number of children; any other value fails with `-32602` and `Invalid directory
cursor`. The method answers any caller, and is bound with the Skills extension (PLG-17). It matches the `uri` exactly as sent,
while `resources/read` normalises a URI first (scheme case, dot segments), so
`skill://selenium-flow/x/../references` names no folder here, though a read of
`skill://selenium-flow/x/../references/_index.md` resolves to that folder's index.

**PLG-67.** Beside each folder are `<folder>/_index.json` and `<folder>/_index.md`, read with plain
`resources/read`, so they pass a proxy that refuses methods it does not know:

| File | Media type | Body |
|---|---|---|
| `_index.json` | `application/json` | exactly the `resources` array `resources/directory/read` returns for the folder, every page joined |
| `_index.md` | `text/markdown` | one `<uri>: <description>` line per child, in the same order, and nothing else |

They are served with the skill. The names are reserved: a skill file
called `_index.json` or `_index.md` is not served: its URI reads as the folder's index, so it is
never a child and neither `_manifest` nor the Skills extension's entry names it (PLG-19). A folder
with either name is not a directory resource, and neither is any folder under it: its URI would be
its parent's index. The files under it still read by their URIs and stay in `_manifest`, but no
folder lists them. A file or folder called `_manifest` at the skill's root is reserved the same
way, since its URI reads as the file list; one under a folder is an ordinary file or folder. A warning names each such
file and folder when the skill loads.

**PLG-68.** A file child's description is the skill's description for `SKILL.md`, a Markdown file's
first `# ` heading outside a code fence, and `File from selenium-flow skill` for any other
file, a Markdown file with no such heading or that is not UTF-8 included. A file read by its URI
resolves to the same description. A supporting file's content never stops the skill from loading; a
`SKILL.md` that is not UTF-8 or cannot be parsed still does (PLG-18).

**PLG-69.** A folder serves no content. `resources/read` of a folder URI fails with `-32602`, the
`data` `{"uri": <uri>}` a missing URI gets, and the message `Resource not found: '<uri>'. <uri> is a
folder: read <uri>/_index.md to list it.` `read_resource` (SURF-17) and `show` refuse it as they
refuse a URI with no resource, `no resource at '<uri>'.`, followed by the same hint.

**PLG-70.** `_manifest` keeps its own job beside the indexes: every file of the skill, recursive,
with size and hash, the resource form of `skills/get`'s manifest, for fetching and verifying a whole
skill. An index is for browsing one folder.

## The prompts

**PLG-23.** `prompts.register` publishes every `plugin/commands/*.md` file as an MCP prompt, named by
the file name without `.md`: `build_flow` and `repair_flow` are shipped. Prompts are served whether
or not the skill is, and listed the same to every caller ([surfaces.md](surfaces.md), SURF-16).

**PLG-24.** A prompt file is YAML frontmatter and a body. The keys read are `description`
(whitespace collapsed; none when empty) and `arguments`; any other key is ignored. `arguments` is a
list of mappings with a `name` and optionally `description`, `required` (default false) and
`default`. The header opens only on a first line that is exactly `---`, trailing whitespace allowed,
and ends at the next such line. A `\r\n` file reads like any other.

**PLG-25.** A placeholder is `{{ name }}`, spaces optional, `name` being a letter or `_` and then
letters, digits or `_`. Single braces are text, so a flow's `${param}` and a JSON example render as
written.

**PLG-26.** A prompt file is refused when:

- it has no frontmatter block or an unterminated one;
- its frontmatter is not a mapping or its YAML does not parse;
- `arguments` is not a list, or an item is not a mapping with a name;
- an argument is both `required` and has a `default`;
- its body has a placeholder no argument declares.

`load_prompts` logs a refused or unreadable file and skips it, and the other prompts and the server
are unaffected. A test loads every shipped prompt strictly.

**PLG-27.** A prompt renders as one user text. A value of `None` or `""` counts as not given. A
placeholder renders as the given value, else the argument's default, else the empty string. A required
argument not given fails with `Missing required arguments: <names>`.

**PLG-28.** `repair_flow`'s `flow` argument completes from the flow names the caller can read, from
`flow://flows`.

**PLG-29.** A failed flow run's hint names `repair_flow` with its `flow` and `step`. Over MCP a
person picks it, since the server offers no tool that fetches a prompt; where the plugin is
installed as Claude Code commands, the model may run it itself (PLG-3). The skill says both. With
the skill served the hint also carries a `read` URI of a reference page and a `section` beside it.

## The agents extension

**PLG-30.** The agents are served when the skill is, and only then: `server.py` registers them beside
the skill, with the skill's name as the only skill an agent may name. With `mcp.skill` off, or a skill
that did not load, nothing is declared and `agents/list` answers `Method not found`. With the skill
served, the extension is declared whatever the folder holds, and whether or not the skill conforms
to the Skills extension. An empty folder gives an empty `agents/list`.

**PLG-31.** The server declares `io.modelcontextprotocol/agents` with the value `{"listChanged": false}`
and binds `agents/list` and `agents/get`. FastMCP declares it on `server/discover`; a middleware
adds it to `initialize` and keeps any extension already there. The methods answer any caller. The
server sends no `notifications/agents/list_changed`.

**PLG-32.** The server serves definitions and the host runs them. An agent is never a resource, a
prompt or a tool.

**PLG-33.** `agents.load` reads the `*.md` files directly in `plugin/agents/`, in file-name order, not those
in subfolders. A file is skipped, with a warning naming it and the reason, when:

- it cannot be read as UTF-8;
- it has no YAML frontmatter, or one that is not a non-empty mapping, or one that does not survive
  JSON;
- its `name` is not a non-empty string, or holds whitespace, a control or invisible character, `/`
  or `@`;
- it has no non-empty string `description`.

**PLG-34.** Two files with one `name`: the first by file name is served, and the second is skipped
with a warning naming the file that holds the name.

**PLG-35.** `mcp/frontmatter.py`, shared with the Skills extension, splits the header: the lines
between a first line of `---` and the next line that is `---` once its trailing whitespace is cut. A
`---` inside a value is not an end. A `\r\n` file loads.

**PLG-36.** `agents/list` returns the cards in name order. A card has `name`; `description`, with
whitespace collapsed; and `capabilities`, the frontmatter's list when it is a list of strings and
`[]` otherwise.

**PLG-37.** `agents/get` takes a required, non-empty `name` and returns:

| Field | Value |
|---|---|
| `agent` | the name |
| `instructions` | the body, stripped; absent when blank |
| `modelRoutingHint` | from `model` (PLG-38); absent when none applies |
| `tools` | always `[]` |
| `_meta` | `{"io.kubed/agent": {"frontmatter": …, "skills": {…}}}` |

**PLG-38.** `model` is lowercased and split into runs of letters and digits. The first run that is
`opus`, `sonnet` or `haiku` gives the hint `{"role": "large"}`, `"medium"` or `"small"`, with
`"vision": false`. `inherit`, a model naming none of them, and a model that is not a string give none.

**PLG-39.** `tools` is empty because the extension allows only the answering server's own tools, and
an agent's tools are the host's to grant. The frontmatter's `tools` list reaches a host only through
`_meta`.

**PLG-40.** `_meta["io.kubed/agent"]` is one shape for every server that serves agents. `frontmatter`
is the header as written. `skills` maps each name in the frontmatter's `skills` list that is the served
skill to `skill://<name>/SKILL.md`; other names are left out, a `skills` that is not a list of strings
counts as none, and the value is `{}` when none resolve.

**PLG-41.** An agent's `instructions` are its body as written. The server rewrites nothing in it: no
`plugin:skill` name, no `${CLAUDE_PLUGIN_ROOT}`. A shipped agent names the skill by its full `skill://`
URI, which a client reads as any resource.

**PLG-42.** `agents/list` has one page: any `cursor` fails with `-32602` and `Invalid agents cursor`.
An unknown name fails with `-32602`, `Agent not found` and `data: {"reason": "agent_not_found"}`. Both
results carry `resultType: "complete"`, `ttlMs: 0` and `cacheScope: "private"`, and each is a deep
copy.

## The explorer agent

**PLG-44.** `plugin/agents/explorer.md` is the one shipped agent. It explores a website for a main
agent, in that agent's workspace and in a sub-session of its own (WS-48), and hands back a short
report. The main agent keeps its own browser meanwhile. Its habit is to try a
saved flow before driving by hand, and to save a flow for what will recur.

**PLG-45.** Its frontmatter holds `name: explorer`; a `description` written for the main agent, saying
that the explorer works in a session of its own, which the hand-off may name, so the main agent keeps
using its own browser; that it starts with no sign-ins of its own; that it needs the question, the
start URL and the values a flow needs, and that it changes
nothing on a site unless the hand-off names the exact step; `model: sonnet`, which routes as `medium`;
`maxTurns: 40`; `skills: [selenium-flow]`; and a `tools` list.

**PLG-46.** The `tools` list names fifteen registered tools: `open_session`, `navigate`, `extract`,
`outline`, `screenshot`, `interact`, `write`, `press_key`, `frame`, `dialog`, `await_control`,
`run_flow`, `save_flow`, `execute_script` and `end_browser`; and the host's resource reader,
`ReadMcpResourceTool` and `ToolSearch` (Claude Code's names), without which a Claude Code subagent
reads no resource, `skill://` included. It uses no host-qualified name (`mcp__…`). It leaves out
`delete_flow`, `resize`, `save_site_data`, `upload_file`, `drag`, `print`, `keep_file`, `show`,
`assert` and `network_body`.

**PLG-47.** The body tells the explorer to read `skill://selenium-flow/SKILL.md` before any browser
call and `FLOWS.md` before its first `save_flow`, following the body where they differ; to work in
the session the hand-off names, or `explorer` when it names none, opening it with
`open_session(session=…)` and passing that `session` on every call, since a subagent that leaves it
out acts in the main agent's session (WS-49); to read that session's state at `session://<name>/…`,
never `workspace://…`, which is the main agent's; to sign in through flows, since a sub-session starts
with no site data; to call `await_control` once on a refusal that names it and stop if a person still
holds the browser; on a connection pinned to one session, to stop at the first refusal saying the
connection is pinned to another session and report under *Couldn't* that it cannot work in a session
of its own, never dropping `session`, which would drive the main agent's browser; and to end its
session's browser when it reports.

**PLG-48.** Where a result or its session's context (`session://<name>`) carries `flows_here`, the explorer applies the
skill's rule to the step in hand before driving by hand. It runs a flow only with values the main agent
gave it or the page shows, never because a flow is hinted, and counts a flow that changes the site as
that change.

**PLG-49.** The explorer saves a flow for a sequence that will plainly recur, with `sites` and `paths`
set so that `flows_here` offers it. Before each save it reads `flow://flows`, and a name listed there,
in the workspace or the shared library, is taken unless it saved that flow in this run. The server does
not enforce this: `save_flow` replaces without asking.

**PLG-50.** The explorer takes no step that changes the site (an order, a message, a deletion, a form
submit, a search or a login included) unless the hand-off names it, and then once. A second time, or
a step not named, goes in its report with the step it would have taken. When unsure it treats a step
as one that changes the site.

**PLG-51.** The explorer stops when the question is answered, when something it was not given blocks
it, when the next step is unnamed and would change the site, when a person still holds the browser
after one `await_control`, or at 40 turns. By about turn 35 it writes its report.

**PLG-52.** The report is Markdown of about 200 words under five headings in this order: Found, Flows
used, Flows saved, Couldn't and Browser. Browser is an origin, a path and a hash route, with no query
string. The report holds no page text beyond the answer and no inline screenshot.

**PLG-53.** Every tool name the explorer's text quotes and the server lists is in its `tools`, and
every URI its body names is served: a `skill://` file exists in the folder, any other is a listed
resource or template. A test holds both.

## A client that does not know the extensions

**PLG-54.** Every client reads the skill as resources, with no extension in play: `SKILL.md` from
`resources/list`, and its other files by the URIs `SKILL.md` names, `skill://selenium-flow/_manifest`
lists or a folder's `_index.md` and `_index.json` name (PLG-14, PLG-67).

**PLG-55.** A client whose model cannot read resources gets `list_resources` and `read_resource`, which
list the same one `skill://` row and read every `skill://` URI (SURF-15).

**PLG-56.** A client lists the prompts with `prompts/list` and renders one with `prompts/get`.

**PLG-57.** The agents are reachable only through `agents/list` and `agents/get`. A client that does
not call them never sees an agent.

## What the instructions say

**PLG-58.** See PROT-28 and PROT-31: with the skill served, the server's instructions end with a pointer to
`skill://selenium-flow/SKILL.md`, and with it off or not loaded they carry none. They mention
nothing else from this area.

**PLG-59.** See PROT-29 and PROT-30: the pointer's wording depends on whether the client can read
resources, and the text is chosen on each handshake.

**PLG-60.** With the skill served, `workspace://current` carries a `guidance` URI for the
`WORKSPACES.md` reference page. With the skill off it carries none.

## Managing a workspace

**PLG-62.** `WORKSPACES.md` has a section for managing a workspace, which an agent
follows when a person wants its config changed. It says that only an admin changes the config, and
an agent never can. It gives three ways to guide the person, in this order:
- the link in `config_url`, to open the admin UI's Config tab;
- the path of `workspace.yaml` to edit by hand when there is no admin UI, as on stdio;
- driving the admin UI with selenium-flow itself, signed in with the admin token held as a secret.

Each way comes with the new YAML in a block that is ready to paste.

**PLG-63.** `FLOWS.md` says to tag a flow with tags already in use, read from
`workspace://current/tags`, and to make up a new tag only when none fits.
