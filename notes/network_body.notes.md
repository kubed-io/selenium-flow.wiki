## Where the id comes from

Ids come from `workspace://network` and look like `3.7`: the navigation, then the request.

## When there is no body

The body lives in the browser, not in this server. It is gone when the browser ends (the call
answers 404) and once the browser drops it, past about 200 MB. A text body comes back up to 100 kB,
and a binary one as its type and size.

## Needs capture

The browser must have been opened with [`open_session`](open_session)`(capture=true)`; an `open_session()` without it
does not inherit capture. The [admin page](Administration)'s Fetch body is the same read.
