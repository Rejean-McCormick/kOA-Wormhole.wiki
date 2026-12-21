## How a jump works

Suppose the user enters `Lévis génie décisions`. The resolver identifies the world, selects the requested view and opens its local preview. A later jump to UNESCO education can carry the same view while keeping Lévis records separate.

1. **Index.** The build collects named destinations and aliases from the local snapshots.
2. **Filter.** The resolver applies the active demo profile and current search scope before returning candidates.
3. **Rank.** It matches normalized words and identifiers. Exact references receive priority. Context, pins and recent visits help order other matches.
4. **Resolve.** The host checks the selected address again and opens a local preview or an embedded simulator.
5. **Return.** The host checks the previous address and restores the corresponding view. The originating activity retains its own draft.

## What identifies a destination

| Family | Example internal reference | Scope to preserve |
| --- | --- | --- |
| School | `pack/primaire-qc/qc-pri-ma-009` | Pack and course |
| University | `uc/math/courses` | Academic site and page |
| Civic world | `kx/levis/levis-genie@decision` | Universe, world and portable view |
| Role workflow | `run/W031/D06` | Case and local decision |
| Street rehearsal | `pilot` | Current simulated participant and phase |
| Reference map | `map/ekole` | Documentation context |

These references identify destinations inside the prototype. For user-facing searches, prefer the examples in [[Search and navigation|Search-and-Navigation]].

## Where to work in the repository

| Source | Responsibility |
| --- | --- |
| `ui/routes.js` | Destination catalogue, profile filtering, normalization, ranking and resolution |
| `ui/main.js` | Search panel, keyboard controls, pins, recents and local notes |
| `ui/host.js` | Destination previews, embedded simulator adapters and profile changes |
| `masks/visibility.js` | Ordered visibility rules for a fixed inventory of controls |
| `masks/road.js` | Street exercise roles, stages, permitted items and action checks |
| `masks/catalog.js` and `masks/suggestions.js` | Proposed destinations, prerequisites and controls |
| `build.js` and `build-pilot.js` | Reproducible local builds of the host and street pilot |

The host keeps each embedded simulator in its own browser frame. The Studio source stays intact. An adapter selects the requested case and step in memory. Generated HTML and `data/index.json` should be rebuilt from their inputs.

Read [[Product integration|Product-Integration]] before connecting an application.
