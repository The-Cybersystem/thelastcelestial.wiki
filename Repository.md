# Repository

*How The Last Celestial's source is built — an Astro static site that turns
markdown into the community site, published to GitHub Pages.*

## What It Is

A static-site repository. Everything players read — rules, governance, lore,
the mod list — is markdown that Astro compiles into plain HTML. There is no
backend: the site itself serves nothing; the two live widgets on the home page
read the world's public feeds (players, map) at render time and fail gracefully
when the world is offline.

## Layout

| Path | What it is |
| - | - |
| `astro.config.mjs` | Site + base path (`/thelastcelestial/`) |
| `package.json` | Astro ^7.29.7; dev/build/preview scripts |
| `src/config.ts` | The one file for server addresses and feeds |
| `src/layouts/` | Page shell, header nav, footer |
| `src/components/` | Live player widget, live map embed |
| `src/pages/` | All content (markdown), routed by file name |
| · `docs/` · `lore/` · `mods/` · `archive/` | Rules & governance · realms & characters · mods · seasons/events/rulings |
| `src/data/` | `version.json` · `modlist.json` |
| `src/styles/` · `public/` | Global CSS · static assets, favicon |
| `scripts/gen-modlist.sh` | Regenerates `modlist.json` from the server pack |
| `.github/workflows/` | Deploy-to-Pages workflow |

## Writing a Page

Content pages are markdowns in `src/pages/`, routed by file name, with three
Front matter keys:

```markdown
---
title: The Overworld
description: The living realm.
layout: ../../../layouts/BaseLayout.astro
---
```

The layout key points at the shared page shell (header, nav, footer);
title/description become the page's <title> and meta description. Site
badges and stats are read from version.json and modlist.json — change the
JSON, the site follows.