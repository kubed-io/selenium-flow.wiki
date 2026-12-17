# Installing

PyPI

```sh
pip install kubed-selenium-flow
selenium-flow
```

uvx

```sh
uvx kubed-selenium-flow
```

Docker Hub

```sh
docker run -i --rm -e GRID_URL kubed/selenium-flow --transport stdio
```

MCP Registry · [io.kubed/selenium-flow](https://registry.modelcontextprotocol.io/v0.1/servers/io.kubed%2Fselenium-flow/versions/latest)

Each needs `GRID_URL`, the Selenium Grid the browsers run on; [over
stdio](#on-your-machine-over-stdio) has the detail.

Connecting a client. For running the server itself, see [Deployment](Deployment), or run it on
your machine [over stdio](#on-your-machine-over-stdio).

Every client needs the server's URL and, if auth is on, its token. [Administration](Administration)
says where the token comes from and how to send it.

## On your machine, over stdio

The server is also a command an MCP client launches and talks to over stdio, with no URL and no
token. It is `io.kubed/selenium-flow` in the [MCP Registry](https://registry.modelcontextprotocol.io),
which lists the two packages below. Each way needs one setting:

| Variable | Required | Is |
|---|---|---|
| `GRID_URL` | yes | The Selenium Grid the browsers run on. Unset, it is `http://localhost:4444`, so the server starts, but every browser call fails without a Grid there |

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

[uv](https://docs.astral.sh/uv/) fetches the package into a cached environment and runs it, so
nothing is installed first. `uvx kubed-selenium-flow@0.4.0` pins a release.

### Docker

```bash
docker run -i --rm -e GRID_URL=http://host.docker.internal:4444 kubed/selenium-flow --transport stdio
```

The image serves HTTP by default, so `--transport stdio` is what makes it a stdio server, and `-i`
keeps its stdin open. `localhost` inside the container is the container itself: reach a Grid on
your machine as `host.docker.internal`, or run with `--network host` on Linux.

### In a client

Claude Code's `.mcp.json`, with uvx; any other way goes in `command` and `args` the same:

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

On stdio the workspace is `stdio`, the transport's own: a stdio client has no URL or headers to
name another. To serve several clients, run it over HTTP instead, as the rest of this page does.

## The URL, and what you can put on it

```
https://selenium.example.com/mcp
```

Name your workspace on it with `?workspace=<name>`, or with an `Sf-Workspace` header when one
credential should always mean one browser; see [Workspaces](Workspaces). Three more parameters:

| Parameter | Header | Does |
|---|---|---|
| `?browser=` | `Sf-Browser` | Which browser new sessions open: `chrome` or `firefox` |
| `?resources=off` or `on` | `Sf-Resources` (or `X-MCP-Resources`) | Whether your client reads MCP resources. With `off` the server gives you the `list_resources` and `read_resource` tools instead. Unset, VS Code is off and every other client is on |
| `?via=extension` or `local` | `Sf-Via` (or `X-MCP-Via`) | How your client already has the plugin's skills, prompts and agent. `extension`: a client extension that carries this server's plugin gives it the skills and the agent; only under `extension` does `skills/list` list the skills, and the listings keep out the skill rows of `resources/list` and list the plugin's prompts. `local`: the plugin is installed on it; the listings leave out all of its skills, prompts and agent. The instructions name the skill it has. Unset, it is `mcp`: the skills list as `skill://` resources, not on `skills/list`, and everything else comes from this server |

The window size, the page-load and script timeouts and the browser version have query and header
forms too, and the header wins when both arrive. The full list is in
[the surfaces spec](https://github.com/kubed-io/selenium-flow/wiki/surfaces).

## Claude Code

Add it to `.mcp.json` in the project, or use `claude mcp add`:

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

Claude Code reads MCP resources, so `workspace://current`, `workspace://files` and the embedded skill
need no tool call, and `read_resource` stays hidden. It renders the image a tool returns, so
`screenshot` is useful there.

It does not implement MCP Apps, so files arrive as the `workspace://files` listing and not as a
thumbnail grid. Open the signed URLs in it, or use the admin UI.

## Claude Desktop

The same shape, in `claude_desktop_config.json`. Claude Desktop implements MCP Apps, so `show(uri)`
draws any resource the server serves, a screenshot or a recording you can play included. Inside a
collapsed tool-result panel you may need to expand it.

## VS Code (Copilot Chat)

`.vscode/mcp.json`, with the token as a prompted input so it never lands in the file:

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

VS Code's model cannot read MCP resources. The server recognises VS Code and gives it
`list_resources` and `read_resource(uri)` without `?resources=off`. You can browse the resources
yourself with *MCP: Browse Resources*, where flow and file names complete in the picker.

VS Code 1.109 and later implement MCP Apps, so the views render inline. They need
`PUBLIC_BASE_URL` set on the server: an app's iframe gets a deny-by-default content policy, and that
setting is what admits the server's own images to it.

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

## Cursor, Goose, and other HTTP clients

Anything that speaks MCP Streamable HTTP works with the URL and a bearer token. If the client cannot
read resources, add `?resources=off`.

## No MCP at all

Every action is also a plain endpoint. [Actions](Actions) has each one, and `GET /openapi.yaml` on a
running server is the machine-readable contract. The contract and the health probes need no token.

```bash
curl -X POST https://selenium.example.com/browser/extract \
  -H "Authorization: Bearer $TOKEN" \
  -H 'Content-Type: application/json' \
  -H "Sf-Workspace: my-workspace" \
  -d '{"selector": {"xpath": "//h1"}}'
```

## Checking it worked

```bash
curl https://selenium.example.com/ready
```

`/ready` needs no credentials. It reports the Grid as `components.grid`: `ok` with how many browsers
are on it, such as `{"status": "ok", "detail": "3 browsers on the Grid"}`, or `failed` with the
reason, and then `/ready` answers 503. With `STORE_ENGINE=redis` it also reports Redis as
`components.store`, and a Redis that does not answer fails it too. It also answers 503 until the
server has finished starting. `/health` says only that the process is up, and names the Grid, where
workspaces are kept, and the store's engine and key prefix.
