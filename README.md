# Genesis — First Light

Genesis is a local-first creative simulation sandbox combining WorldForge,
Founder, Butterfly, and Spark. The web application operates entirely in the
browser using JavaScript modules and IndexedDB, with no API key required.

## Run locally

Use a static web server from the project root:

```sh
python -m http.server 8000 --directory dist
```

Open http://localhost:8000. Modern browsers support the required JavaScript modules and IndexedDB.

## Tests

```sh
node test.mjs
```

## Versions

- 0.1.0: First Light playable alpha — universe creation, entities, company/product
  finances, historical branches, ideas, news, import/export, and local saves.
- 0.1.1: Living Connections patch — modeled jobs, nation prosperity/stability,
  company headquarters, CEO influence/trust, evolving relationships and
  cross-entity economic feedback.

The original 0.1 commit remains in Git history. The AI narrative adapter is a
source-level extension hook only; no live AI provider is configured.
Societal and economic indicators are fictional, simplified simulation models.
Export your universes regularly; browser data is not synchronized.

No open-source license has been selected. Do not assume that repository
visibility grants permission to redistribute or modify this code.

## Planned roadmap

| Version | Codename |
| --- | --- |
| 0.2 | Living Worlds |
| 0.3 | Empire |
| 0.4 | Fracture |
| 0.5 | Imagination |
| 0.6 | Beyond |
| 1.0 | Genesis |

These are planned milestones; scope and timing may change.
