# Kubernetes

Running the server in a [Kubernetes](https://kubernetes.io/) cluster, beside its Grid. For the other
ways to run it, see [Deployment](Deployment).

## The Deployment

Run the server beside the Grid, in a Deployment with one replica, and give it these:

- The config file as a ConfigMap. Render `config.yaml` with a `configMapGenerator`, mount it at
  `/etc/selenium-flow/config.yaml`, and set `CONFIG_FILE` to that path.
- A generated token. An External Secrets `Password` generator mints it and an `ExternalSecret`
  turns it into a Secret the Deployment reads with `envFrom`, so no value exists in git or in a
  vault first. [Authentication](Authentication#rotating-it) has the rotation.
- Labels declared on the generated Secret, if you deploy with `kubectl apply --applyset`. A Secret
  that inherits the `ExternalSecret`'s labels looks like a member of the applyset, and the next
  apply prunes it, rotating the token out from under every client.
- An emptyDir at `/tmp` when the root filesystem is read-only. Uploads stage there, and without it
  they fail with *"No usable temporary directory"*.
- `enableServiceLinks: false` on the pod, so a Service named `redis` cannot inject a `REDIS_PORT`
  that stops the boot ([Configuration](Configuration#the-environment-is-lenient-the-file-is-not)).
- `terminationGracePeriodSeconds` above `GRACEFUL_TIMEOUT` (15 s by default) plus any preStop
  sleep, so a rollout lets the calls in flight finish ([Configuration](Configuration#server)).

## One host, two halves

Put the Grid console and this server on one origin, the Grid at `/` and the server under `/flow`.
The admin UI frames the Grid console as a tab, and on one origin the console's live view needs no
cross-origin exception. With Traefik and a `stripPrefix` middleware:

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

Traefik matches the longest path first, so `/flow` wins over the Grid's catch-all. There are two
ways to handle the prefix:

- Strip it at the ingress, as above. The server runs at its root and knows nothing of the mount, so
  `PUBLIC_BASE_URL` must say where it really lives: `https://selenium.example.com/flow`.
- Set `ROUTE_PREFIX=/flow` and drop the `stripPrefix`. The served paths and the public URL then
  agree, and a link the server hands out works without a second setting to keep in step.

The admin UI works either way, since it derives everything from its own path. `/health`,
`/started` and `/ready` answer at the root only, whatever the prefix, so a probe does not depend on
the choice. `/info` answers at the root and under the prefix.

## Behind agentgateway

An [agentgateway](https://agentgateway.dev/) in front of `/mcp` can register this server two ways.
Set `mcp.provider` in neither: for Keycloak it makes the gateway rewrite the issuer, and RFC 9207
clients then reject it (agentgateway#3668).

The gateway names the workspace for a caller and sends it as `Sf-Workspace`. A Claude.ai connector
sends one static header for the whole organisation, so without a name in the URL every member shares
one browser ([Workspaces](Workspaces#name-it)).

The gateway holds the token. It validates the caller's Keycloak JWT and sends the server's own token
to the backend as `Authorization: Bearer <value>`. The server sees the admin and needs no `oidc`
settings:

```yaml
kind: AgentgatewayPolicy
spec:
  backend:
    auth:
      secretRef:
        name: selenium-flow-token
        key: AUTH_TOKEN
```

Or the server verifies. With `oidc.issuer`, `oidc.audience`, `oidc.jwks_uri` and `oidc.roles` set
(see [Configuration](Configuration)), the gateway passes the caller's JWT on, and the server checks
it and sees who is calling:

```yaml
kind: AgentgatewayPolicy
spec:
  backend:
    auth:
      passthrough: {}
```

Either way the REST routes and signed links stay token-only, and the gateway routes `/mcp` alone.

---

See also: [Deployment](Deployment) · [Authentication](Authentication) ·
[Configuration](Configuration)
