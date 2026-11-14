# selenium-flow

One browser, many calls. Drive a real Chrome or Firefox on Selenium Grid from an agent over MCP, or
from anything else over plain HTTP. The same actions, the same server, and a browser that stays where
you left it.

The [README](https://github.com/kubed-io/selenium-flow) is the tour. This is the manual. The exact
rules are in [the spec](https://github.com/kubed-io/selenium-flow/wiki/Specification).

## Where to go

| You want to | Read |
|---|---|
| Connect a client: Claude, VS Code, n8n, Cursor, curl | **[Installing](Installing)** |
| Run the server: stdio, HTTP, Docker, Kubernetes | **[Deployment](Deployment)** |
| Set an option | **[Configuration](Configuration)** |
| Name a workspace, or recover a dead browser | **[Workspaces](Workspaces)** |
| Make a token, use the admin UI, share a file | **[Administration](Administration)** |
| Look up one action's parameters | **[Actions](Actions)** |
| Save a sequence and replay it in one call | **[Flows](Flows)** |
| Type a password nothing ever shows you | **[Secrets](Secrets)** |
| Keep a download or a screenshot past the browser that made it | **[Files](Files)** |

## The shape of it

```
   agent  ──── MCP  /mcp ─────▶  ┌───────────────┐        ┌───────────────┐
                                 │ selenium-flow │ ─────▶ │ Selenium Grid │ ──▶ 🌐
workflow  ──── HTTP /browser ──▶ └───────────────┘        └───────────────┘
                                  holds no browser          the browser
                                                            lives here
```

The browser lives on the Grid, and the caller names the workspace that holds it, so the server can
restart or scale to zero without anyone losing a tab.

- **State carries over.** Log in once and every later call is logged in. A browser left on the wrong
  page makes your next XPath fail for a reason that has nothing to do with the XPath.
- **Slots are scarce.** The Grid runs a handful of browsers, and an abandoned one holds its slot
  until it is reaped. Close the browser when you are done.

## Ten seconds in

```bash
docker compose up --build
```

That starts the server and a Grid for it to drive, with auth off. Then:

```bash
curl -X POST localhost:8000/browser \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "width": 1280, "height": 800}'
```

Point an MCP client at `http://localhost:8000/mcp`. Open the admin UI at `localhost:8000` and use a
workspace's Live tab to watch the browser work.
