# Authentication

The server's token, and signing in with [OIDC](https://openid.net/developers/how-connect-works/).
Who may drive which browser is on [Workspaces](Workspaces#name-it). The rules are in the [auth
spec](https://github.com/kubed-io/selenium-flow/wiki/auth-and-roles).

## The token

`AUTH_TOKEN` turns on authentication for every surface at once. Unset, the server is open, which
suits a local `docker compose up` and nothing else.

The same value signs file links, the event stream's links and the live view's, so rotating it also
revokes every link already handed out.

### Making one

Any long random string works. Keep it alphanumeric so it survives being pasted into a client config:

```bash
openssl rand -hex 32
```

In Kubernetes, let External Secrets generate it so no value is ever written by hand; see
[Kubernetes](Kubernetes#the-deployment).

### Using it

```
Authorization: Bearer <token>
```

The HTTP routes, `/admin/*` included, also accept the bare token as the whole header value. `/mcp`
needs `Bearer`.

`/health`, `/started` and `/ready` at the root, `/info` at the root and under `ROUTE_PREFIX`, and
`/openapi.yaml`, `/openapi.json`, the admin page and its `/live.js` need no token, so a kubelet or a
client can read them before signing in. The probes answer at the root only, whatever the prefix.
Every other route needs a token, a signature or a sign-in.

### Rotating it

1. Replace the value. In Kubernetes, delete the generated Secret and let the generator remake it.
2. Restart the server (`kubectl rollout restart`). A value read with `envFrom` does not reload, so
   the pod keeps the old one until it restarts.
3. Update every client. Anything holding the old token now gets a 401, and every signed file link
   stops working.

## Signing in to the admin UI with OIDC

For people to sign in to the admin UI with the issuer, add a client for it in the realm:
`selenium-flow-admin`, *Client authentication* off (public), *Standard flow* only, PKCE `S256`,
*Valid redirect URIs* the UI's own URL (`https://selenium.example.com/flow/`), *Web origins* `+`,
and the client scope that puts the [MCP](https://modelcontextprotocol.io/) audience and the `roles`
claim in a token as a default scope. Then set `oidc.client_id: selenium-flow-admin` and
`oidc.admin_roles: [admin]`. The page shows *Sign in with OIDC* under the token field, and a person
without an admin role is told so. Do not set `oidc.audience` to the client id: the admin door would
then accept an ID token.

---

See also: [Administration](Administration) · [Workspaces](Workspaces#name-it) ·
[Kubernetes](Kubernetes)
