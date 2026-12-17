## Over MCP it is one argument, `uri`

The example above is generated from the HTTP route, which takes the folder and the name as two path
segments. The tool takes the composed address instead:

```
keep_file(uri="workspace://files/screenshots/hangar-check.png")
```

Every listing hands you this `uri` on each entry, so there is nothing to build by hand. [Files](Files) explains the four sections and how to share a kept file. A URI that
names a file already in Files is accepted too, and `keep_file` answers with that file, unchanged.
