# Kubernetes

Run the server in a [Kubernetes][] cluster, beside its [Selenium Grid][]. This covers what the
Deployment needs, how to put the Grid and the server on one host, and how to register the server
behind [agentgateway][]. For the other ways to run it, see [Deployment](Deployment).

## The Deployment

Run the server in a Deployment with one replica, next to the Grid, and give it these:

- The config file as a ConfigMap. Render `config.yaml` with a [Kustomize][] `configMapGenerator`,
  mount it at `/etc/selenium-flow/config.yaml`, and set `CONFIG_FILE` to that path.
- A generated token. An [External Secrets][] `Password` generator mints it and an `ExternalSecret`
  turns it into a Secret the Deployment reads with `envFrom`, so no value exists in git or in a
  vault first. [Authentication](Authentication#rotating-it) has the rotation.
- Labels declared on the generated Secret, if you deploy with `kubectl apply --applyset`. A Secret
  that inherits the `ExternalSecret`'s labels looks like a member of the applyset, and the next
  apply prunes it, which rotates the token out from under every client.
- An emptyDir at `/tmp` when the root filesystem is read-only. Uploads stage there, and without it
  they fail with *"No usable temporary directory"*.
- `enableServiceLinks: false` on the pod, so a Service named `redis` cannot inject a `REDIS_PORT`
  that stops the boot ([Configuration](Configuration#the-environment-is-lenient-the-file-is-not)).
- `terminationGracePeriodSeconds` above `GRACEFUL_TIMEOUT` (15 s by default) plus any preStop
  sleep, so a rollout lets the calls in flight finish ([Configuration](Configuration#server)).

## One host for the Grid and the server

Put the Grid console and this server on one origin, the Grid at `/` and the server under `/flow`.
The admin page frames the Grid console as a tab, and on one origin the console's live view needs no
cross-origin exception. With [Traefik][] and a `stripPrefix` middleware, the Ingress looks like
this:

```yaml
annotations:
  traefik.ingress.kubernetes.io/router.middlewares: flow-selenium-flow-strip@kubernetescrd
spec:
  rules:
  - host: selenium.example.com
    http:
      paths:
      - path: /flow
        pathType: Prefix
        backend: { service: { name: selenium-flow, port: { name: http } } }
      - path: /
        pathType: Prefix
        backend: { service: { name: selenium-grid-selenium-hub, port: { number: 4444 } } }
```

This is a fragment, not a whole manifest: change the host, the middleware name and the Service names
to yours. Traefik matches the longest path first, so `/flow` wins over the Grid's catch-all. The
prefix can be handled two ways:

- Strip it at the ingress, as above. The server runs at its root and knows nothing of the mount, so
  `PUBLIC_BASE_URL` must say where it really lives: `https://selenium.example.com/flow`.
- Set `ROUTE_PREFIX=/flow` and drop the `stripPrefix`. The served paths and the public URL then
  agree, and a link the server hands out works without a second setting to keep in step.

The admin page works either way, since it derives everything from its own path. `/health`,
`/started` and `/ready` answer at the root only, whatever the prefix, so a probe does not depend on
the choice. `/info` answers at the root and under the prefix. `/ready` answers 503 while the Grid
is unreachable or has no node up, which restarting this server does not fix, so use `/health` for a
liveness probe ([Installing](Installing#checking-it-worked) says what each reports).

## Behind agentgateway

An [agentgateway][] in front of `/mcp` can register this server two ways. Leave `mcp.provider` unset
in both: for [Keycloak][] it makes the gateway rewrite the issuer, and RFC 9207 clients then reject
it (agentgateway#3668).

The gateway names the workspace for a caller and sends it as `Sf-Workspace`. A Claude.ai connector
sends one static header for the whole organisation, so without a name in the URL every member
shares one browser ([Workspaces](Workspaces#name-it)).

**The gateway holds the token.** It validates the caller's Keycloak JWT and sends the server's own
token to the backend as `Authorization: Bearer <value>`. The server sees the admin and needs no
[OIDC][] settings:

```yaml
kind: AgentgatewayPolicy
spec:
  backend:
    auth:
      secretRef:
        name: selenium-flow-token
        key: AUTH_TOKEN
```

**Or the server verifies.** With `oidc.issuer`, `oidc.audience`, `oidc.jwks_uri` and `oidc.roles`
set (see [Configuration](Configuration)), the gateway passes the caller's JWT on, and the server
checks it and sees who is calling:

```yaml
kind: AgentgatewayPolicy
spec:
  backend:
    auth:
      passthrough: {}
```

Either way the REST routes and signed links stay token-only, and the gateway routes `/mcp` alone.

---

See also: [Authentication](Authentication) for the token and OIDC · [Configuration](Configuration)
for every setting · [Deployment](Deployment) for stdio, HTTP and Docker

[agentgateway]: https://agentgateway.dev/
[External Secrets]: https://external-secrets.io/
[Keycloak]: https://www.keycloak.org/
[Kubernetes]: https://kubernetes.io/
[Kustomize]: https://kustomize.io/
[OIDC]: https://openid.net/developers/how-connect-works/
[Selenium Grid]: https://www.selenium.dev/documentation/grid/
[Traefik]: https://traefik.io/traefik/
