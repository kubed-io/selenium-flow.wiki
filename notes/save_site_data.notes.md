## When to save

Save once a sign-in is confirmed, not before: check the page shows you are in,
then call `save_site_data`. Save again after a setting you want kept. A save
replaces the cookies and adds this page's storage beside other sites', so
signing in to a second site does not lose the first.

## What restore does

Every browser opened for the session gets the saved data back, including the
one that replaces a reaped browser. Cookies are set before the first page;
storage for the site you open on is in place when it loads, and storage for the
others arrives when you first navigate there. A result carries a `site_data`
hint only when something was restored, is waiting, or was forgotten in that
call. `open_session(restore_site_data=false)` opens with nothing and deletes
what was saved, which is how you start as a new user.

## Limits

IndexedDB is not saved. An httpOnly cookie cannot be set from a script, so its
value is restored through the browser's own channel and shown as `•••` on every
surface. A save after signing out saves you signed out. Saved data lives with
the session's record and expires with it: never on this server's disk, and with
the Redis store as durable as Redis. A site that stores what you typed — a
token typed through a secret and kept in localStorage — makes it readable in
site data; httpOnly cookies stay masked.
