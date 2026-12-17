# Secrets

Put a password on the server and an agent can type it into a page without ever seeing it. A secret is a named set of keys, such as `nextcloud` with `username` and `password`. An
operator puts it on the server, or an admin maps one for a workspace or types one in for a while.
A caller can type a secret and can never read one: no tool, resource or report returns a value.

That matters because a password an agent holds is in its transcript, its tool call and whatever its
host logs. A password it only names is in none of them. The [secrets spec][secrets-spec] has the
exact rules.

To use a secret in a saved sequence, see [Flows](Flows#typing-a-secret).

## Putting secrets on the server

Set `SECRETS_DIRS` to a directory, or several separated like `PATH`. Inside, put one directory per
secret and one file per key, the shape [Kubernetes][] mounts a `Secret` in:

```
/secrets/
└── nextcloud/
    ├── username
    ├── password
    ├── _description        # optional
    └── _allowed_urls       # one origin per line
```

The file name is the key and the file's contents are the value. `_description` describes the secret.
`_allowed_urls` lists the sites it may be typed on, one bare origin per line:

```
https://nextcloud.example.com
```

A secret with no `_allowed_urls` is refused: it cannot be bound, and the listing says what to fix.
There is no wildcard. With no `SECRETS_DIRS`, no `secrets.entries` in the config file, no global
temp secret, and no secret mapped in the workspace's own `workspace.yaml` or added to it as a temp
secret, the feature is off for that workspace, and `secret://secrets` says so instead of returning
an empty list.

## What a caller sees

[`secret://secrets`](list_secrets) returns names, keys and sites, never values.

| Field | Means |
|---|---|
| `keys` | what may be named as `key` |
| `allowed_urls` | the only sites it may be typed on, as exact origins |
| `scope` | `global` (the server's, seen by every workspace) or `workspace` (this workspace's own) |
| `temp` | an admin added it, and it expires at `expires_at` unless it is used |
| `refused` | why it cannot be used yet, and which file or setting to fix |

## Binding one

Give [`write`](write) a `secret` in place of `text`:

```
write(selector={"css": "#password"}, secret={"name": "nextcloud", "key": "password"})
```

The result carries `"text_from": "secret"` and no value. The same argument goes in a flow step's
`args`; see [Flows](Flows). If the value shows up later in a result, an error or a resource, it comes
back as `[secret:nextcloud/password]`.

- Only `write` takes a secret.
- A secret is never part of a string. A flow parameter can be written into any argument as
  `${name}`; a secret cannot, so no flow can send one into a URL or a script.
- A `write` with a `secret` takes neither `text` nor `url`, so navigate in a call of its own first.
  The site check reads the page the browser is on when it types, and a `write` that navigated would
  be checked against the page it was leaving.

A secret is typed only when the browser is on one of its `allowed_urls`, compared as an exact origin:
scheme, host and port. `https://nextcloud.example.com.evil.test` is not a match, and neither is plain
`http://`. A refusal names the page the browser was on and the sites it would have accepted.

## What this does not protect

Once a value is typed into a page, anything that reads the page can read it back, `execute_script`
included. The server keeps the value out of what it returns; it cannot remove it from the page. A
screenshot or a recording shows it in any field that is not a password field.

## Secrets in the config

The config file's `secrets.entries` adds to what the directories hold. It can give a directory's
secret a description or a leash, replace one of its keys, or define a whole secret with no directory.
A key is one of three kinds:

```yaml
keys:
  password:
    file: /run/secrets/nextcloud/password
  token:
    env: AUTH_TOKEN
  username:
    value: demo
```

A `file` or `env` key is read when it is bound and never cached. Prefer those: `value` writes the
secret into the config file itself. [Configuration](Configuration) has the file's other keys.

The Secrets tab in the admin page ([Administration](Administration)) flags a secret that cannot be used yet (`unusable until fixed`), a key
whose file or variable is missing (`key unresolved`), and an `inline value`. A temp secret carries a
`temp` pill and a countdown, `expires in 18 h`.

## A workspace's own secrets

An admin can map a file or an environment variable already on the server as a secret for one
workspace, under `secrets.entries` in that workspace's `workspace.yaml`. No other workspace sees it.
It is written in the admin page's Config tab, or with `PUT /admin/workspaces/{key}/config`; no tool
writes one, and it needs the server's `data.dir`.

```yaml
secrets:
  entries:
    app:
      description: The app's admin          # optional
      allowed_urls: [https://app.example.com]
      keys:
        password:
          file: /mnt/app/password
        token:
          env: APP_TOKEN
          masked: false
```

- Each key is `file` or `env`, never `value`: a workspace never holds a secret's value. The key is
  read when it is used, and may name any file or variable the server's process can read, but not
  the server's own credentials: `AUTH_TOKEN`, what `secrets.temp.key` names, or the service-account
  token, nor any file under `/proc`, which holds the server's environment. Such a mapping is
  refused when it is saved, and a file edited by hand that names one refuses every call in that
  workspace until it is fixed.
- `allowed_urls` is required: a mapping without one is refused when it is saved, and a file edited
  by hand without one refuses every call in that workspace until it is fixed.
- A global secret of the same name wins. The save is refused, naming it. A global secret added on
  the server later leaves the workspace's listed as `refused` until it is renamed.

## Temp secrets

An admin can type a secret's value into the admin API, for every workspace or for one, and an agent
can type it at once on its allowed sites. It goes away after a stretch without use. No tool adds
one, and the server never writes one to disk.

In the admin page, **Add temp secret** on the Secrets tab adds one for every workspace, and the same
button on a workspace's own Secrets tab adds one for that workspace. A workspace's temp secret has **Move to global** and **Delete**, and a global one has **Delete**.
No value is ever shown. The API below is what those buttons call.

```
POST /admin/secrets                                     # for every workspace
POST /admin/workspaces/{key}/secrets                    # for one workspace

{"name": "app", "description": "The app's admin",
 "keys": {"username": "admin", "password": "…"},
 "allowed_urls": ["https://app.example.com"], "ttl": 86400}
```

- `name`, `keys` and `allowed_urls` are required, and `allowed_urls` is a list of bare origins as
  above. `description` and `ttl` are optional. The answer is the secret's listing entry, never a
  value.
- `ttl` is how long it lasts after it was added or last typed, in seconds: from 3600 (an hour) to
  7776000 (90 days), 86400 (a day) by default. Only typing it with `write` or a flow step starts the
  clock again: listing it, scrubbing with it, or opening its workspace does not. An entry's
  `expires_at` says when it goes, as of the listing.
- A name a mounted, configured or mapped secret already holds is refused. If one appears later, the
  temp secret is listed `refused` and that secret stands. A global temp secret wins over a
  workspace's of the same name the same way.
- There is no edit. Delete it with `DELETE /admin/secrets/{name}` or
  `DELETE /admin/workspaces/{key}/secrets/{name}` and add it again.
- `POST /admin/workspaces/{key}/secrets/{name}/move` with `{"to": "global"}` moves a workspace's
  temp secret to every workspace, keeping its sites and its time left.

Temp secrets are kept where `store.engine` keeps workspaces ([Configuration](Configuration)). With
`memory`, the default, a restart loses them, and replicas do not share them. With `redis` they are
in [Redis][], and while Redis is down every call whose result needs scrubbing fails and no secret can be
typed: the server will not return a result it could not check.

### Sealing them

Set `secrets.temp.key` in the config file to keep the values encrypted in the store with
AES-256-GCM. It names a file or an environment variable holding 32 random bytes in base64, never the
key itself:

```sh
openssl rand -base64 32 > /run/secrets/temp-key
```

That path needs a mounted `/run/secrets` or root. Write the file anywhere the server can read and
name that path below.

```yaml
secrets:
  temp:
    key:
      file: /run/secrets/temp-key    # or env: TEMP_SECRETS_KEY
```

A key that is missing or is not base64 of 32 bytes stops the boot, naming the file or the variable.
With a key, a copy of the store shows no value, and a sealed secret whose sites, name or workspace
were changed in the store is refused. A secret added before the key was set keeps working. One
sealed under another key is listed `refused` and must be added again. There is no rotation: a new
key means adding the sealed secrets again. The admin listings' `temp` block says whether the values
are sealed, and `warn_plaintext` is true when they sit in a [Redis][] with no key and no
`redis.password`.

## A parameter or a secret?

A parameter is for what varies between runs, and a secret for what must not be seen. An email
address is a parameter. Its password is a secret.

---

See also: [Flows](Flows) for typing a secret in a saved sequence · [`write`](write) for the argument
· [Administration](Administration) for the Secrets tab · [Workspaces](Workspaces) for what a
workspace's own library holds

[Kubernetes]: https://kubernetes.io/
[Redis]: https://redis.io/
[secrets-spec]: https://github.com/kubed-io/selenium-flow/wiki/secrets-and-scope
