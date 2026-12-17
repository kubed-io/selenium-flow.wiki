# Getting started

On this page you run the server and a browser on your own machine, drive the browser over HTTP,
watch it live, and hand it to an agent. You need [Docker](https://docs.docker.com/get-started/) with
Compose, and `git`.

## 1. Start the server and a Grid

```bash
git clone https://github.com/kubed-io/selenium-flow.git && cd selenium-flow
docker compose up --build
```

The first build takes a few minutes. When the log says `Uvicorn running on http://0.0.0.0:8000`, the
server is on port 8000 with auth off, and a [Selenium
Grid](https://www.selenium.dev/documentation/grid/) with one Chromium is beside it on port 4444.
Leave it running and use a second terminal.

## 2. Open a browser

```bash
curl -X POST localhost:8000/browser \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "width": 1280, "height": 800}'
```

`demo` is the workspace's name. You made it up, and saying it again is how you get this browser
back. The answer names the browser, its version and the page it is on.

## 3. Watch it

Open `http://localhost:8000` in your own browser. That's the [admin UI](Administration). Open the
`demo` workspace and its Live tab: you're looking at the Grid's browser, on example.com.

## 4. Read the page

```bash
curl -X POST localhost:8000/browser/extract \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' \
  -d '{"selector": {"xpath": "//p"}}'
```

The text of the page's first paragraph comes back. The browser is still open on the same page, and
every call after this one finds it there.

## 5. Hand it to an agent

Point an [MCP](https://modelcontextprotocol.io/) client at
`http://localhost:8000/mcp?workspace=demo`. In [Claude
Code](https://code.claude.com/docs/en/overview), put this in `.mcp.json` in any project folder and
start Claude Code there:

```json
{
  "mcpServers": {
    "selenium-flow": {
      "type": "http",
      "url": "http://localhost:8000/mcp?workspace=demo"
    }
  }
}
```

Ask it what the page in its browser says. It joins the same `demo` browser you opened with `curl`,
and you can watch it work in the Live tab. Other clients are on [Installing](Installing).

## 6. Close the browser

```bash
curl -X DELETE localhost:8000/browser -H 'Sf-Workspace: demo'
```

The browser goes and its Grid slot is free. The workspace remembers the page, so a later
`POST /browser` with `{}` as its body reopens on example.com. Stop the server with Ctrl+C in the
first terminal, then `docker compose down`.

## Where next

- Save what the agent did as a [flow](Flows) and replay it in one call.
- Give it a password it can type and never read, with [Secrets](Secrets).
- Run the server for real: [Deployment](Deployment), with a token from
  [Authentication](Authentication).

---

See also: [Installing](Installing) · [HTTP API](HTTP-API) · [Workspaces](Workspaces) · [Live
view](Live-View)
