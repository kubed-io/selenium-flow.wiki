# Secrets

A secret is a named set of keys, such as `nextcloud` with `username` and `password`, that an operator
put on the server. A caller can use one and can never see one. No tool, resource or report returns a
value.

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

**A secret with no `_allowed_urls` is refused**: it cannot be bound, and the catalogue says what to
fix. There is no wildcard. With no `SECRETS_DIRS` and no `secrets.entries` in the config file, the
feature is off, and `secret://secrets` says so rather than returning an empty list.

## What a caller sees

`secret://secrets` returns names, keys and sites, never values.

| Field | Means |
|---|---|
| `keys` | what may be named as `key` |
| `allowed_urls` | the only sites it may be typed on, as exact origins |
| `refused` | why it cannot be used yet, and which file or setting to fix |

## Binding one

Give [`write`](write) a `secret` instead of `text`:

```
write(selector={"css": "#password"}, secret={"name": "nextcloud", "key": "password"})
```

The result carries `"text_from": "secret"` and no value. The same argument goes in a flow step's
`args`; see [Flows](Flows). In every report and error the server replaces the typed value with
`[secret:nextcloud/password]`.

- Only `write` takes a secret. No other action has a `secret` argument.
- A secret is never part of a string. A flow parameter is written `${name}` into any argument; a
  secret is not, so no flow can send one somewhere by writing it into a URL or a script.
- Give `secret` or `text`, never both, and navigate first in its own step. The site check reads the
  page the browser is on at the moment of typing, so a `write` that also navigated would be checked
  against the page it was leaving.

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

A `file` or `env` key is read at the moment it is bound, never cached. Prefer those: `value` writes
the secret into the config file itself. See [Configuration](Configuration) for the file.

The Secrets tab in the admin UI flags a secret that cannot be used yet (`unusable until fixed`), a key
whose file or variable is missing (`key unresolved`), and an `inline value`.

## A parameter or a secret?

A parameter is for what varies between runs; a secret is for what must not be seen. An email address
is a parameter. Its password is a secret.

---

[Flows](Flows) · [`write`](write) · [Deployment](Deployment)
