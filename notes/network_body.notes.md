## Where the id comes from

Ids come from `workspace://network` and look like `3.7`: the navigation, then
the request.

## When there is no body

The body lives in the browser, not in this server. It is gone when the browser
ends (the call answers 404) and once the browser drops it, past about 200 MB.

A text body comes back up to 100 kB; a binary one as its type and size.

## Needs capture

`open_session(capture=true)` must have been used; capture is not inherited by
an `open_session()` without it. The admin UI's Fetch body is the same read.
