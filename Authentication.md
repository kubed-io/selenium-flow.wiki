# Authentication

On this page you turn on the server's token, use it from a client, rotate it, and let people sign in
to the admin page with [OIDC][]. The token guards every surface at once; OIDC is an extra door for
people at the admin page. Who may drive which browser is on [Workspaces](Workspaces#name-it). The
exact rules are in the [auth spec][auth-spec].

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

Put the output in `AUTH_TOKEN` on the server. In [Kubernetes](Kubernetes#the-deployment), let
[External Secrets][] generate it so no one writes a value by hand.

### Using it

Send the token on every request:

```
Authorization: Bearer <token>
```

The HTTP routes, `/admin/*` included, also accept the bare token as the whole header value. `/mcp`
needs `Bearer`. [Installing](Installing) shows where each client puts the header, and
[HTTP API](HTTP-API) shows it in a `curl`.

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

## Signing in to the admin page with OIDC

With OIDC on, people sign in to [the admin page](Administration) with your identity provider
instead of pasting the token. The token still works beside it. Do these in the provider's realm and
in the server's config:

1. Add a client for the page named `selenium-flow-admin`. Set *Client authentication* off (public)
   and *Standard flow* only, with PKCE `S256`.
2. Set *Valid redirect URIs* to the page's own URL (`https://selenium.example.com/flow/`) and *Web
   origins* to `+`.
3. Give the client a scope that puts the [MCP][] audience and the `roles` claim in a token as a
   default scope.
4. In the server's config, set `oidc.client_id: selenium-flow-admin` and `oidc.admin_roles: [admin]`.

The page now shows *Sign in with OIDC* under the token field, and a person without an admin role is
told so. Do not set `oidc.audience` to the client id: the admin door would then accept an ID token.
For the server to verify tokens from agents too, see [Behind
agentgateway](Kubernetes#behind-agentgateway).

---

See also: [Installing](Installing) for where each client sends the token · [Administration](Administration)
for the page you sign in to · [Kubernetes](Kubernetes) for the gateway setups · [Configuration](Configuration)
for the `oidc.*` settings

[auth-spec]: https://github.com/kubed-io/selenium-flow/wiki/auth-and-roles
[External Secrets]: https://external-secrets.io/
[MCP]: https://modelcontextprotocol.io/
[OIDC]: https://openid.net/developers/how-connect-works/
