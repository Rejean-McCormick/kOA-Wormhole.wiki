<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Use the actual source revision and owner confirmation for a destination. The catalogue contains 100 role records, 695 suggested role mappings and 170 workshop decisions; these mappings are not production route bindings. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Connect one workflow first

Start with two people acting on the same item. For example, the inspector needs a plan revision and its evidence. The site supervisor needs a field observation and a way to send it. Give both people the same Workroom, then identify which controls each needs at that step.

The following guidance describes a **production integration target**. The offline host uses a local catalogue and simulated profiles.

## Agree on ownership

| Component | Responsibility |
| --- | --- |
| Koali Spaces | List available applications and views, select a valid route and preserve the return point. |
| Wormhole | Search and rank permitted destinations. Present the owner and context of each result. |
| kOA Graph and GitHub Audit | Supply reference names, mappings and related concepts for discovery. |
| Orgo | Own operational cases, tasks and execution evidence. |
| Konnaxion | Own civic participation, decisions and public accountability. |
| Ékole and Moodle | Resolve educational context, audience and course access in their respective environments. |
| Konfid and the destination service | Supply scoped policy decisions where integrated and enforce each read or action at the destination. |

## Implement the smallest useful change

1. Put the existing product mark inside a keyboard-accessible button. Preserve an explicit route to the current product’s home.
2. Reuse the product’s registered routes. Match each route to a stable identifier, visible title, context label and safe fallback.
3. Request only results the person may discover. Apply this rule to counts, suggestions, recent items and pins as well as search.
4. Pass a scoped reference. Let the receiving product retrieve its own permitted data and recheck the current version.
5. Apply the workflow mask to controls the user may access. Keep required warnings and the path back reachable. Explain missing prerequisites beside the action.
6. Keep unsaved work at its source. If leaving would discard it, let the person stay or resolve the draft first.

## Test failure paths

| Condition | Expected behaviour |
| --- | --- |
| A saved favourite loses permission | Suppress its private label and deny activation. |
| A world release changes | Revalidate the target. Use a safe collection if a local item has no valid equivalent. |
| The receiving service is offline | Preserve the origin. Report availability as unverified when the evidence is stale. |
| A prerequisite is withdrawn | Reopen dependent work and retain independent evidence. |
| A user follows a link twice | Navigation alone creates no second submission, approval or publication. |

Validate one complete journey before adding more routes. Measure wrong destinations, failed returns and lost drafts alongside speed. Track aggregate results using fictional exercises.

Continue with [[Testing and troubleshooting|Testing-and-Troubleshooting]] and [[Catalogue sources|Catalogue-Sources]].
