# Installing

On this page you install the server, point your client at it, and check that it answers. The server
runs three ways: as a command your client launches (stdio), as a Docker container, or as a service
you reach by URL. Pick the one that matches where your [MCP][] client runs.

| Way | Command | Good for |
|---|---|---|
| [pip][] | `pip install kubed-selenium-flow` | One person, one machine |
| [uvx][] | `uvx kubed-selenium-flow` | The same, with nothing to install first |
| [Docker Hub][] | `docker run -i --rm -e GRID_URL kubed/selenium-flow --transport stdio` | The same, in a container |
| A URL | [Deployment](Deployment) or [Kubernetes](Kubernetes) | A team, or [n8n][] and other clients that cannot launch a command |

The server is also listed in the [MCP Registry][] as [io.kubed/selenium-flow][registry-entry].

Every way needs `GRID_URL`, the address of the [Selenium Grid][] the browsers run on. Want to see it
work first? [Getting started](Getting-Started) brings up a server and a Grid with one command.

## On your machine, over stdio

An MCP client can launch the server as a command and talk to it over stdio, with no URL and no
token. Set one variable:

| Variable | Required | Is |
|---|---|---|
| `GRID_URL` | yes | The Grid the browsers run on. Unset, it is `http://localhost:4444`, so the server starts, but every browser call fails until a Grid answers there |

Every other setting is optional; [Configuration](Configuration) lists them.

### pip

```bash
pip install kubed-selenium-flow
GRID_URL=http://localhost:4444 selenium-flow
```

The package installs the command twice, as `selenium-flow` and as `kubed-selenium-flow`. It needs
Python 3.11 or later and nothing else.

### uvx

```bash
GRID_URL=http://localhost:4444 uvx kubed-selenium-flow
```

[uv][] fetches the package into a cached environment and runs it, so nothing is installed first.
To pin a release, add it after an `@`: `uvx kubed-selenium-flow@<version>`. The versions are on the
[release history][pypi-history] page of the package's [PyPI][] listing.

### Docker

```bash
docker run -i --rm --add-host=host.docker.internal:host-gateway \
  -e GRID_URL=http://host.docker.internal:4444 kubed/selenium-flow --transport stdio
```

The image serves HTTP by default, so `--transport stdio` makes it a stdio server, and `-i` keeps its
stdin open. Inside the container `localhost` is the container itself, so a Grid on your machine is
`host.docker.internal`. Docker Desktop on macOS and Windows resolves that name already; on Linux
the `--add-host` flag teaches the container what it means. On Linux you can also drop both and run
with `--network host` and `GRID_URL=http://localhost:4444`.

### In a client

Here is [Claude Code][]'s `.mcp.json`, with uvx. Any other way goes in `command` and `args` the
same:

```json
{
  "mcpServers": {
    "selenium-flow": {
      "command": "uvx",
      "args": ["kubed-selenium-flow"],
      "env": {
        "GRID_URL": "http://localhost:4444"
      }
    }
  }
}
```

On stdio the workspace is always `stdio`: a stdio client has no URL or headers to name another. To
serve several clients, run the server over HTTP and use the rest of this page.

## The URL, and what you can put on it

An HTTP client connects to the server's `/mcp` path:

```
https://selenium.example.com/mcp
```

Name your workspace on it with `?workspace=<name>`, or with an `Sf-Workspace` header when one
credential should always mean one browser. [Workspaces](Workspaces) explains what a name does. Three
more parameters:

| Parameter | Header | Does |
|---|---|---|
| `?browser=` | `Sf-Browser` | Which browser new sessions open: `chrome` or `firefox` |
| `?resources=off` or `on` | `Sf-Resources` (or `X-MCP-Resources`) | Whether your client reads MCP resources. With `off` the server gives you the `list_resources` and `read_resource` tools instead. Unset, VS Code is off and every other client is on |
| `?via=extension` or `local` | `Sf-Via` (or `X-MCP-Via`) | How your client already has the plugin's skills, prompts and agent. `extension`: a client extension that carries this server's plugin gives it the skills and the agent; only under `extension` does `skills/list` list the skills, and the listings keep out the skill rows of `resources/list` and list the plugin's prompts. `local`: the plugin is installed on it; the listings leave out all of its skills, prompts and agent. The instructions name the skill it has. Unset, it is `mcp`: the skills list as `skill://` resources, not on `skills/list`, and everything else comes from this server |

The window size, the page-load and script timeouts and the browser version have query and header
forms too, and the header wins when both arrive. [The surfaces spec][surfaces] has the full list.

If the server has auth on, every client also sends the token. [Authentication](Authentication)
says where it comes from.

## Claude Code

Add the server to `.mcp.json` in the project, or use `claude mcp add`:

```json
{
  "mcpServers": {
    "selenium-flow": {
      "type": "http",
      "url": "https://selenium.example.com/mcp",
      "headers": {
        "Authorization": "Bearer ${SELENIUM_FLOW_TOKEN}"
      }
    }
  }
}
```

Set `SELENIUM_FLOW_TOKEN` in your shell first. If auth is off on the server, leave `headers` out.

Claude Code reads MCP resources, so `workspace://current`, `workspace://files` and the embedded
skill need no tool call, and `read_resource` stays hidden. It renders the image a tool returns, so
[`screenshot`](screenshot) is useful there.

It does not implement [MCP Apps][], so files arrive as the `workspace://files` listing and not as
a thumbnail grid. Open the signed URLs in it, or use the admin page ([Administration](Administration)).

## Claude Desktop

Use the same shape, in `claude_desktop_config.json`. Claude Desktop implements MCP Apps, so
`show(uri)` draws any resource the server serves, a screenshot or a recording you can play
included. Inside a collapsed tool-result panel you may need to expand it.

## VS Code (Copilot Chat)

Put this in `.vscode/mcp.json`. The token is a prompted input, so it never lands in the file:

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "selenium_flow_token",
      "description": "Bearer token for selenium-flow",
      "password": true
    }
  ],
  "servers": {
    "selenium-flow": {
      "type": "http",
      "url": "https://selenium.example.com/mcp",
      "headers": { "Authorization": "Bearer ${input:selenium_flow_token}" }
    }
  }
}
```

[VS Code][]'s model, in [Copilot][] Chat, cannot read MCP resources. The server recognises it and
gives it `list_resources` and `read_resource(uri)` without `?resources=off`. You can browse the
resources yourself with *MCP: Browse Resources*, where flow and file names complete in the picker.

VS Code 1.109 and later implement MCP Apps, so the views render inline. They need `PUBLIC_BASE_URL`
set on the server: an app's iframe gets a deny-by-default content policy, and that setting is what
admits the server's own images to it.

## n8n

Use an MCP Client Tool node attached to an AI Agent, with an `httpBearerAuth` credential, and put
two things on the URL:

```
https://selenium.example.com/mcp?resources=off&workspace=my-agent
```

- `?resources=off`, because n8n has no notion of MCP resources. The server then gives the agent
  `read_resource`.
- `?workspace=`, because n8n opens a new MCP transport for every tool call, so nothing tied to the
  transport is ever found again.

Name the workspace in the URL and not in the credential when the credential is shared: an
`Sf-Workspace` header on it binds everything that uses it to one browser.

n8n's agent cannot see an image a tool returns. A screenshot is saved by default, so put the `url`
of the result's `file` in the reply: n8n's chat renders markdown images, so `![shot](url)` works.

To call actions from an ordinary workflow node, with no agent, see [HTTP API](HTTP-API).

## Cursor, Goose, and other HTTP clients

Anything that speaks MCP Streamable HTTP works with the URL and a bearer token. [Cursor][] does. If
the client cannot read resources, add `?resources=off`.

## Checking it worked

```bash
curl https://selenium.example.com/health
curl https://selenium.example.com/ready
```

Neither needs credentials.

- `/health` says the process is up. It names the Grid, where workspaces are kept, and the store's
  engine and key prefix. Use it to check liveness.
- `/ready` says the server can take a call. It reports the Grid as `components.grid`: `ok` with
  the number of open sessions, such as `{"status": "ok", "detail": "3 browsers on the Grid"}`, or
  `failed` with the reason, and then `/ready` answers 503. The count is `0` when nothing is open.
  With `STORE_ENGINE=redis` it also reports [Redis][] as `components.store`, and a Redis that does
  not answer fails it too. It answers 503 until the server has finished starting.

A Grid with no free slot reports itself not ready. On a Grid with one browser, `/ready` answers 503
`the Grid is not ready` while that browser is open, and `ok` again once it ends. That is by design,
not a fault: the Grid is full. Probe `/health` for "is the server up".

---

See also: [Getting started](Getting-Started) for a first run · [Deployment](Deployment) to serve it
by URL · [Authentication](Authentication) for the token · [Workspaces](Workspaces) for what the name
on the URL does

[Claude Code]: https://code.claude.com/docs/en/overview
[Copilot]: https://github.com/features/copilot
[Cursor]: https://cursor.com/
[Docker Hub]: https://hub.docker.com/r/kubed/selenium-flow
[MCP]: https://modelcontextprotocol.io/
[MCP Apps]: https://modelcontextprotocol.io/extensions/apps/overview
[MCP Registry]: https://registry.modelcontextprotocol.io/
[n8n]: https://n8n.io/
[pip]: https://pip.pypa.io/en/stable/
[PyPI]: https://pypi.org/project/kubed-selenium-flow/
[pypi-history]: https://pypi.org/project/kubed-selenium-flow/#history
[Redis]: https://redis.io/
[registry-entry]: https://registry.modelcontextprotocol.io/v0.1/servers/io.kubed%2Fselenium-flow/versions/latest
[Selenium Grid]: https://www.selenium.dev/documentation/grid/
[surfaces]: https://github.com/kubed-io/selenium-flow/wiki/surfaces
[uv]: https://docs.astral.sh/uv/
[uvx]: https://docs.astral.sh/uv/guides/tools/
[VS Code]: https://code.visualstudio.com/
