## Troubleshoot a visit

| Symptom | First check |
| --- | --- |
| The file opens on Maple Street without a university catalogue. | Open `kOA-Wormhole-v2.html`. The shorter filename belongs to the original street pilot. |
| The search panel opens in French. | Press Escape, then select **EN**. Some original destination names stay in French. |
| A search finds no matches. | Clear the current scope with **Search everywhere**. Check the demo profile before changing it. |
| The same name appears twice. | Compare the site, world or universe on each row. An academic site and a civic simulation can legitimately share a name. |
| The step opens but cannot be completed. | Read its prerequisites and required actor. Opening a step does not satisfy its checks. |
| An interruption is missing from search. | Open the case and use **Role brief** to enable the interruption in Studio. |
| A pin disappeared after reopening. | Check the demo profile and whether the browser allows local storage for the file. |
| An online map does not load. | The map link needs a connection. The local catalogue and simulators work offline. |

## Rebuild from source

Use Node.js 24 from the repository root. The build and unit tests use built-in Node modules.

```sh
node build.js
node --test masks/*.test.js wayfinder.test.js
```

The build regenerates both HTML files, the combined search index and the proposed destination mappings. The tests cover the course collections, civic worlds, role visibility, direct step references and case boundaries.

The optional browser test uses Playwright and Chromium. Set `CHROME_BIN` to a local Chromium executable if needed.

```sh
node browser-test.js
```

## Release checks

- Confirm that each of the 765 baseline references ranks its own case and decision first.
- Switch from a Lévis decision view to UNESCO education, then return. Check both the retained view and the isolated note.
- Try the same university search under Explorer and Pupil, age 8. Restricted results should be absent from the latter.
- Reach Nadia’s site check in the pilot, leave one item unfinished, change applications and return.
- Check keyboard dismissal, focus restoration, narrow layouts and both host languages.

When reporting a problem, include the release, demo profile, exact query, selected result, expected behaviour and observed behaviour. Remove private information.

Return to [[Getting started|Getting-Started]] or review [[Architecture|Architecture]].
