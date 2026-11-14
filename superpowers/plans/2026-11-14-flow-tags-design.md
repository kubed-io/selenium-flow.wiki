# Tags on a flow

**Status: DRAFT 2026-11-14, issue #160.** The rulings are Dr K's, from the chat of that day. No
plan, and nothing built. The requirements it proposes are FLOW-52, FLOW-53 and UI-70.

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

## Open

1. **What a tag may be:** its characters, its case (is `Login` the same tag as `login`?), its
   length, and how many a flow may have.
2. **Whether an agent can ask by tag:** a `tag` argument on `list_flows`, or tags in the listing
   only. Ruling 3 says the first cut is the admin UI.
3. **Whether the filter picks one tag or several,** and whether several means any or all.

## Out of scope

The workspace's tag filter for `global` flows (ruling 4), and tags on anything but a flow.
