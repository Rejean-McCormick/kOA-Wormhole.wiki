## Schools have separate course collections

Ékole provides the shared learning engine. The Québec and Pastorale collections have independent identifiers, materials and publication states.

| Collection | Pack ID | Indexed titles | Example |
| --- | --- | ---: | --- |
| Ékole Québec | `primaire-qc` | 202 | `QC-PRI-MA-009` finds the division lesson |
| Ékole Pastorale | `ecole-pastorale` | 32 | `Pastorale Cana` finds the first Cana lesson |

These 234 entries include candidate and unpublished material. The demo does not verify approval or enrolment.

## Universities can share a route

Try these queries in sequence.

| Query | University site | Site key |
| --- | --- | --- |
| `UCCKK cours` | Univers-Cité King Klown | `uckk` |
| `UCChrétien cours` | Univers-Cité chrétienne | `ucc` |
| `UC math cours` | Univers-Cité des mathématiques | `math` |

The three course pages share the path `/local/uckk/courses.php`. The site determines which course collection the path represents. Check the institution in the result before choosing a page.

## Konnaxion separates location from view

A **universe** groups worlds. A **world** defines the local context. A **view** determines what you are looking at there, such as decisions or impact tracking.

1. Search for `Lévis génie décisions` and add a fictional note.
2. Search for `UNESCO éducation`. Wormhole keeps the Decisions view. The Lévis note stays behind.
3. Return to Lévis. Check the note, then search for `Lévis mobilité impact` to request a different view explicitly.

A label can describe more than one kind of destination. `Kristal Farms` identifies both a universe and a world inside Konvergence Koali. `UCKK` identifies an academic site and a civic simulation. Each result includes its location so that the choice stays visible.

See [[Catalogue sources|Catalogue-Sources]] for the full inventory and [[Architecture|Architecture]] for address resolution.
