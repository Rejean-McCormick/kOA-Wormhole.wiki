<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The current v2 HTML combines a bilingual indexed catalogue with role/workshop simulations; the original street pilot remains a separate artifact. Existing integration markers open the local launcher rather than silently handing over authority. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## What the catalogue represents

The prototype uses source snapshots so its searches are reproducible offline. The inventory describes what was indexed for the demonstration. A connected installation must check active releases, availability and access before showing a destination.

| Source family | Coverage in the v2 demo |
| --- | --- |
| Konnaxion | 7 universes containing 68 worlds |
| Ékole | 202 Québec course titles and 32 Pastorale course titles |
| University sites | UCKK, UCC and UC Math |
| kOA-Workflow | 100 role exercises and 14 workshops |
| kOA Graph | 13 Mosaic world mappings and reference information for 24 functional chains |

The 13 Mosaic scenarios can appear in Konnaxion, Workflow Studio and the reference map. Each opens a different view of a related scenario. Counting these appearances as separate workshops would inflate the total.

## Source registers

- [Konnaxion universe manifests](https://github.com/Rejean-McCormick/Konnaxion-Worlds/tree/597bcb0c8ff41410a8e0dc7e7e6ac77bb365f089/universes) provide world names and identifiers.
- [Ékole Québec](https://github.com/Rejean-McCormick/Ekole-Quebec/blob/632cf3150842472edd08cafaad3c3feb809be5c3/pack.json) and [Ékole Pastorale](https://github.com/Rejean-McCormick/Ekole-Pastorale/blob/6ad747a0d548f7b96256da5e1f0bfb0df884bd7e/pack.json) identify separate collections and publication states.
- [UCKK site context](https://github.com/Rejean-McCormick/UCKK/blob/47c2cb8dc9c4ac34240776a2cbceca3591cc5010/local/uckk/classes/local/public_site_context.php) identifies the academic site behind shared page paths.
- [Workflow 1.1.0 role files](https://github.com/Rejean-McCormick/kOA-Workflow/tree/831d721e632e7dc14f53ec08a3bf08c197d00152/data/roles) supply the role records and their decisions.
- [kOA Graph world connections](https://github.com/Rejean-McCormick/kOA-Audit/blob/bba6826cc1236bca600ef70c11cecf389612d196/docs/data/koa-world-connections.v1.json) supply bilingual labels, keywords and proposed relationships.
- [Koali Spaces module selector](https://github.com/Rejean-McCormick/Koali-Spaces/blob/7538127f777e95b9049bb45f45967aad199c8928/src/components/shell/ModuleSelector.tsx) provides the starting point for a connected product selector.

## Updating the index

Record the reviewed revision in `SOURCES.md`. Update the source records under `data/` and `source/data/`, preserve stable identifiers and check for name collisions. Rebuild with `node build.js`. Compare the new catalogue against the previous one and update affected examples, counts and tests together.

Treat proposed destinations in `masks/role-destinations.json` and `masks/destinations.json` as review material. Product owners still need to confirm the actual routes, controls and permissions.

See [[Product integration|Product-Integration]] for ownership and [[Testing and troubleshooting|Testing-and-Troubleshooting]] for the verification commands.
