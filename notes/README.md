# notes/

Hand-written prose for the generated action pages.

Every page under [Actions](Actions) is rendered from `openapi.yaml` by
`scripts/generate_wiki.py`, so editing one directly is pointless — the next run
overwrites it. Anything a schema cannot express goes here instead:

    wiki/notes/screenshot.md   ->  appended to the screenshot page

Create `notes/<tool>.md` and its contents are included near the bottom of that
tool's page, below the generated tables and above the footer links. Regenerating
leaves it alone.

Use it for the things worth saying that a parameter table cannot: why one
approach is cheaper than another, what a failure usually means, the trap that
cost somebody an afternoon. Not for restating a parameter's type.

This file is not a page — GitHub renders it in the wiki's file listing rather
than as `notes/README`, and nothing links to it.
