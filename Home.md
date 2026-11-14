# selenium-flow

Drive a real Chrome or Firefox on Selenium Grid from an agent over MCP, or from anything else over
plain HTTP. The browser stays open between calls, with its page, cookies and scroll position.

The [README](https://github.com/kubed-io/selenium-flow) is the tour, and its quick start runs the
server locally in two commands. These pages say when and how to use each part. The exact rules are
in [the spec](https://github.com/kubed-io/selenium-flow/wiki/Specification).

## Where to go

| You want to | Read |
|---|---|
| Connect a client: Claude, VS Code, n8n, Cursor, curl | [Installing](Installing) |
| Run the server: stdio, HTTP, Docker, Kubernetes | [Deployment](Deployment) |
| Set an option | [Configuration](Configuration) |
| Name a workspace, or recover a dead browser | [Workspaces](Workspaces) |
| Make a token, use the admin UI, share a file | [Administration](Administration) |
| Look up one action's parameters | [Actions](Actions) |
| Save a sequence and replay it in one call | [Flows](Flows) |
| Type a password you are never shown | [Secrets](Secrets) |
| Keep a download or a screenshot past the browser that made it | [Files](Files) |

## Before your first call

The browser lives on the Grid, and the workspace you name leads back to it, so the server can
restart without anyone losing a tab.

- State carries over. Sign in once and every later call is signed in. A browser left on the wrong
  page makes your next selector fail for a reason that has nothing to do with the selector.
- The Grid runs a handful of browsers, and an abandoned one holds its slot until it is reaped.
  [Close it](Workspaces#always-close) when you are done.
