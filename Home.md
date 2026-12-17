# Selenium Flow

**One browser, many calls.** Selenium Flow gives an AI agent a real Chrome or Firefox on your own
[Selenium Grid](https://www.selenium.dev/documentation/grid/) and keeps it open between calls, on
the same page and still signed in. Agents drive it over [MCP](https://modelcontextprotocol.io/);
an [n8n](https://n8n.io/) workflow or a script drives the same actions over plain HTTP.

The [README](https://github.com/kubed-io/selenium-flow) is the tour. These pages say how to use
each part, and [the spec](https://github.com/kubed-io/selenium-flow/wiki/Specification) holds the
exact rules.

## Where to go

### Start

| You want to | Read |
|---|---|
| Run it on your machine and drive your first browser | [Getting started](Getting-Started) |
| Install it and connect Claude, [VS Code](https://code.visualstudio.com/), n8n, [Cursor](https://cursor.com/) or another client | [Installing](Installing) |

### Do a task

| You want to | Read |
|---|---|
| Run the server with stdio, HTTP or Docker | [Deployment](Deployment) |
| Run it in a Kubernetes cluster, beside the Grid | [Kubernetes](Kubernetes) |
| Make a token, or let people sign in with [OIDC](https://openid.net/developers/how-connect-works/) | [Authentication](Authentication) |
| Drive the browser from curl, a script or an n8n HTTP Request node | [HTTP API](HTTP-API) |
| Save a sequence of steps and replay it in one call | [Flows](Flows) |
| Let an agent type a password it never sees | [Secrets](Secrets) |
| Stay signed in when the browser is replaced | [`save_site_data`](save_site_data) |
| Keep a download, a screenshot or a recording, and share it | [Files](Files) |
| Watch an agent's browser and take it over | [Live view](Live-View) |
| Find your way around the admin page | [Administration](Administration) |

### Look something up

| You want to | Read |
|---|---|
| One action's arguments, answer and endpoint | [Actions](Actions) |
| A setting, in all three spellings | [Configuration](Configuration) |

### Understand why

| You want to | Read |
|---|---|
| Workspaces, sessions, and why a browser comes back | [Workspaces](Workspaces) |
| Every requirement, one area per page | [Specification](https://github.com/kubed-io/selenium-flow/wiki/Specification) |

## Before your first call

- State carries over. Sign in once and every later call is signed in. A browser left on the wrong
  page makes your next selector fail for a reason that has nothing to do with the selector.
- The Grid runs a handful of browsers, and an abandoned one holds its slot until it is reaped.
  [Close it](Workspaces#always-close) when you are done.

## The family

Selenium Flow is built on [kubed-mcp](https://github.com/kubed-io/quick-mcp/wiki), the
[FastMCP](https://gofastmcp.com/) platform that also runs
[mcp-kb](https://github.com/kubed-io/mcp-kb/wiki), which serves [Agent
Skills](https://agentskills.io/) and prompts from git and
[WebDAV](https://datatracker.ietf.org/doc/html/rfc4918), and
[Hotline](https://github.com/kubed-io/hotline/wiki), which connects agents over MCP and
[A2A](https://a2a-protocol.org/).

---

See also: [Getting started](Getting-Started) · [Installing](Installing) · [Actions](Actions)
