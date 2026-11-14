## When to save

Save once a sign-in is confirmed, not before: check the page shows you are in,
then call `save_site_data`. One save keeps every cookie, the localStorage of
each site a call has ended on — read in a hidden tab that never loads the site —
and the sessionStorage of the page it is on. Each save replaces the last, so a
save after signing out saves you signed out.

## What restore does

Every browser opened in the workspace has it all back before `open_session`
returns, including the one that replaces a reaped browser: cookies first, then
each site's storage, then the page's sessionStorage, then the first page.
`open_session` names the sites in `site_data`; after a reopen, the first result
carries that report once, beside `reopened`. `open_session(restore_site_data=false)`
opens with nothing and deletes what was saved, which is how you start as a new
user; where the workspace has been is kept.

## Limits

IndexedDB is not saved, and sessionStorage only for the page saved on. Only sites in the workspace's
history are read, and a site whose service worker answers the hidden tab keeps its last saved storage
unless you save while on it. An httpOnly cookie is restored through the browser's own channel and
shown as `•••` on every surface. Saved data lives with the workspace's record and expires with it. A
site that stores what you typed, such as a token typed through a secret and kept in localStorage,
makes it readable in site data. The full list is in the
[site data spec](https://github.com/kubed-io/selenium-flow/wiki/site-data).
