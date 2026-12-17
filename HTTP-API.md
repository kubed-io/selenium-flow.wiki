# HTTP API

Every action an agent calls over [MCP](https://modelcontextprotocol.io/) is also a plain HTTP
endpoint, with the same arguments and the same answer. Use it from `curl`, a script, or an
[n8n](https://n8n.io/) HTTP Request node, when there is no agent in the loop. The rules are in the
[surfaces spec](https://github.com/kubed-io/selenium-flow/wiki/surfaces).

## One call per action

The examples below run against the [Getting started](Getting-Started) server on `localhost:8000`,
which has auth off. For your own server, change the address and add
`-H "Authorization: Bearer $TOKEN"` with your server's token ([Authentication](Authentication)).

Name your workspace on every call with the `Sf-Workspace` header (or `?workspace=` on the URL).
Open a browser first:

```bash
curl -X POST localhost:8000/browser \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' \
  -d '{"url": "https://example.com", "width": 1280, "height": 800}'
```

Then call actions. The body is the tool's arguments as JSON:

```bash
curl -X POST localhost:8000/browser/extract \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' \
  -d '{"selector": {"xpath": "//p"}}'
```

`GET /browser` says where the workspace's browser is, as `workspace://current` does over MCP.

Every route and its method is on its action's page under [Actions](Actions). Most are `POST
/browser/<action>`; a few differ, such as `POST /browser/press-key` and `POST /browser/script`.

## Flows over HTTP

Save a flow with `PUT /flows/{name}` and run it with `POST /flows/{name}/runs`, in the browser
you have open. Flows need `DATA_DIR` set on the server, which the quick start's compose file leaves
off; see [Flows](Flows).

```bash
curl -X PUT localhost:8000/flows/read-example \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' \
  -d '{"steps": [{"tool": "navigate", "args": {"url": "https://example.com"}},
                 {"tool": "extract", "args": {"selector": {"xpath": "//p"}}, "return": true}]}'

curl -X POST localhost:8000/flows/read-example/runs \
  -H 'Sf-Workspace: demo' -H 'Content-Type: application/json' -d '{}'
```

## Closing the browser

`DELETE /browser` ends the browser and gives its Grid slot back. The workspace keeps its page and
settings, so the next `POST /browser` opens where you left off.

```bash
curl -X DELETE localhost:8000/browser -H 'Sf-Workspace: demo'
```

## From n8n

In an n8n HTTP Request node, set the method and URL of the action, add the `Sf-Workspace` header
(and `Authorization` when auth is on), and send the arguments as a JSON body. Each node is one
call, and the browser stays open between nodes, so a workflow can open it in one node, fill a form
in the next and read the result in a third. Give the workflow its own workspace name so it never
shares a browser with an agent.

For an n8n AI Agent, use the MCP Client Tool node instead; [Installing](Installing#n8n) has the
setup.

## Errors

A failure is `{"error": "<what went wrong and what to do>"}` with a status that says what to do
next: a 400 for a call to fix, such as an action before `open_session`, and a 409 while a person
has control of the browser ([Live view](Live-View)). The statuses are in the
[errors spec](https://github.com/kubed-io/selenium-flow/wiki/errors-and-logging).

## The contract

`GET /openapi.yaml` (or `/openapi.json`) on a running server is the
[OpenAPI](https://www.openapis.org/) 3.1 document for every route, and needs no token. Each
operation names its MCP tool or resource in `x-mcp-tool` or `x-mcp-resource`. A test holds every
action to being both a tool and a route.

---

See also: [Actions](Actions) · [Flows](Flows) · [Workspaces](Workspaces) · [Installing](Installing)
