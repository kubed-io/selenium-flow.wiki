# Secrets

A secret is a named set of keys, such as `nextcloud` with `username` and `password`, that an operator
put on the server, or an admin mapped for one workspace. A caller can type one and can never see
one: no tool, resource or report returns a value.

A password an agent holds is in its transcript, its tool call and whatever its host logs. A password
it only names is in none of them. The exact rules are in the
[secrets spec](https://github.com/kubed-io/selenium-flow/wiki/secrets-and-scope).

## Putting secrets on the server

Set `SECRETS_DIRS` to a directory, or several separated like `PATH`. Inside, put one directory per
secret and one file per key, the shape Kubernetes mounts a `Secret` in:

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
There is no wildcard. With no `SECRETS_DIRS`, no `secrets.entries` in the config file and no secret
mapped in the workspace's own `workspace.yaml`, the feature is off for that workspace, and
`secret://secrets` says so instead of returning an empty list.

## What a caller sees

[`secret://secrets`](list_secrets) returns names, keys and sites, never values.

| Field | Means |
|---|---|
| `keys` | what may be named as `key` |
| `allowed_urls` | the only sites it may be typed on, as exact origins |
| `scope` | `global` (the server's, seen by every workspace) or `workspace` (this workspace's own) |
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
  password: {file: /run/secrets/nextcloud/password}
  token: {env: AUTH_TOKEN}
  username: {value: demo}
```

A `file` or `env` key is read when it is bound and never cached. Prefer those: `value` writes the
secret into the config file itself. [Configuration](Configuration) has the file's other keys.

The Secrets tab in the admin UI flags a secret that cannot be used yet (`unusable until fixed`), a key
whose file or variable is missing (`key unresolved`), and an `inline value`.

## A workspace's own secrets

An admin can map a file or an environment variable already on the server as a secret for one
workspace, under `secrets.entries` in that workspace's `workspace.yaml`. No other workspace sees it.
It is written in the admin UI's Config tab, or with `PUT /admin/workspaces/{key}/config`; no tool
writes one, and it needs the server's `data.dir`.

```yaml
secrets:
  entries:
    app:
      description: The app's admin          # optional
      allowed_urls: [https://app.example.com]
      keys:
        password: {file: /mnt/app/password}
        token: {env: APP_TOKEN, masked: false}
```

- Each key is `file` or `env`, never `value`: a workspace never holds a secret's value. The key is
  read when it is used, and may name any file or variable the server's process can read.
- `allowed_urls` is required: a mapping without one is refused when it is saved, and a file edited
  by hand without one refuses every call in that workspace until it is fixed.
- A global secret of the same name wins. The save is refused, naming it. A global secret added on
  the server later leaves the workspace's listed as `refused` until it is renamed.

## A parameter or a secret?

A parameter is for what varies between runs, and a secret for what must not be seen. An email
address is a parameter. Its password is a secret.

---

[Flows](Flows) · [`write`](write) · [Deployment](Deployment)
