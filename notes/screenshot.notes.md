## Read text with `extract`

Screenshot when the appearance is the answer: layout, styling, a chart that exists only once
rendered. For text, [`extract`](extract) is far cheaper.

## `bytes` is the blank-capture check

A capture of a page that never painted is still a valid PNG, only a small one. Compare `bytes`
against a floor of a couple of thousand. A tight threshold is flaky: a full-page capture of a mostly
white page is only about 10 KB.

## `width` and `height` leave the window resized

They are a resize, not a capture option, and every later call sees the new size. `full_page` grows
the window to the document height for the capture and puts it back.

## Whether the caller can see it

Over [MCP](https://modelcontextprotocol.io/) the image is a real image content block, and Claude Code and Claude Desktop render it ([Installing](Installing) lists what each client does).
Several clients do not, and n8n's agent cannot see one at all, so the base64 costs about 18k tokens
for nothing. When a person will look at the result, give them the `url` of the saved file: it opens
in any browser with no bearer token, and it is signed and time-limited when the server has a token
to sign with. Screenshots are saved by default ([Files](Files) says where), so the link is normally there; `save=false` opts
out, and a server with no `DATA_DIR` returns `file_error` and the image instead.
