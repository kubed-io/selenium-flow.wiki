# Tags on a flow

> **History.** Drafted 2026-11-14 for issue #160; rulings 5 to 9 settled its Open list on
> 2026-11-17, and the build is the [workspace config round](2026-11-17-workspace-config-round.md).
> Its requirements are FLOW-52, FLOW-53 and FLOW-55 to FLOW-58 in
> [saved-flows.md](../specs/saved-flows.md) and UI-70, UI-76 and UI-77 in
> [admin-ui.md](../specs/admin-ui.md).

## Brief

Flows pile up in a workspace's library and in `global`, and nothing groups them. Dr K: "tags on a
flow, then in the UI I can filter by tag."

## Rulings

1. **A flow has tags** (Dr K, 11-14).
2. **The admin UI filters flows by tag** (Dr K, 11-14).
3. **That is the whole first cut** (Dr K, 11-14: "initially the feature would just be having tags
   on the flow in the first place and the UI being able to filter by them, then anything else
   beyond that would be some future feature request that would now be enabled").
4. **A workspace choosing its `global` flows by tag comes later,** with the workspace config
   (Dr K, 11-14; [the workspace config design](2026-11-14-workspace-config-design.md)).

## Proposal *(the orchestrating session's, not ruled)*

- `tags` is an optional top-level key of the flow document, a list of short strings, saved and
  validated like `sites` and `paths` ([saved-flows.md](../specs/saved-flows.md), FLOW-2 and FLOW-3).
- A library listing carries each flow's tags, because the admin's filter reads the listing.
- Tags group flows. They don't place them: which flows a page offers stays the business of `sites`
  and `paths` (FLOW-19).

5. **A tag is a short lowercase string, and nothing more to the code** (Dr K, 11-17: "like gha
   issue labels"). Letters, digits and `:`, `_`, `-`, `/`, `.`, starting with a letter or a digit.
   Case does not matter: a tag is saved in lowercase. `foo:bar` and `foo/bar` are delimiters a
   person may use for structure; the code never splits on them. GitHub caps a label at 50
   characters, and so does a tag.
6. **A filter is a list of rows,** each row tags joined by commas that a flow must all carry, and a
   flow passes when any row matches. The admin UI and the workspace config's `global` flow filter
   read it the same way (Dr K, 11-17).
7. **Adding a tag in the admin UI offers the tags already in use** in the workspace's library and
   in `global` (Dr K, 11-17).
8. **The agent sees the tags in use in its context,** at `workspace://current/tags`, and the flow
   schema's description of `tags` names that URI, so an agent reaches for the existing tags at the
   moment it sets them (Dr K, 11-17).
9. **The tags in use are read just in time and cached,** under the library's revision as
   `flows_here` is (Dr K, 11-17).

Settled below: 1 (ruling 5; at most 20 tags on a flow), 2 (ruling 8: the agent reads them, no
argument on a tool), 3 (ruling 6).

## Open

1. **What a tag may be:** its characters, its case (is `Login` the same tag as `login`?), its
   length, and how many a flow may have.
2. **Whether an agent can ask by tag:** a `tag` argument on `list_flows`, or tags in the listing
   only. Ruling 3 says the first cut is the admin UI.
3. **Whether the filter picks one tag or several,** and whether several means any or all.

## Out of scope

The workspace's tag filter for `global` flows (ruling 4), and tags on anything but a flow.
