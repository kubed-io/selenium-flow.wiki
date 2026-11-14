## The default way to read a page

A [`screenshot`](screenshot) of text costs orders of magnitude more, cannot be quoted back, and may
be a picture of a page that had not finished rendering. Take one only when the appearance is the
answer.

## `//body` is usually too much

It returns the whole document, navigation and cookie banners included, and on a large page that is
most of what you pay for. A narrower selector reads the part of the page you need.

## `html` and `text`

`text` is what a person sees: collapsed whitespace, nothing from hidden elements. `html` is
`innerHTML`, so it keeps markup, attributes and content that is present but invisible, except the
`value` of a password input. When a value lives in an attribute, neither helps: use
[`execute_script`](execute_script) and return it.

## An empty result or a timeout

The element is waited for, so an empty string means it was found and holds nothing, and a timeout
means it never appeared. The usual causes are timing and frames, not the selector: the content
renders after a request that has not landed, or it lives inside an iframe, where no selector can see
it until [`frame`](frame) has switched in.

## Many values, one call

Each call is a round trip to the Grid. One `execute_script` that returns an array of the values you
want costs one.
