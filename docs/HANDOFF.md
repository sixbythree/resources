# Handoff — Six HQ Resources

## What it is
Public resource libraries served at **six-hq.com/resources**. First library: **Design** at six-hq.com/resources/design.

## Stack
- Static site, no build step: HTML + CSS + vanilla JS
- Content is data: JSON files fetched at runtime
- Fonts: Google Fonts — Archivo (headings), Inter variable 100..900
- Palette: six-hq (Black #030303, Indigo #2C057D, Blue #064AA7, Magenta #E30069, Orange #FF4100, Off-white #F7F7F7)

## Hosting
- GitHub: sixbythree/resources (public)
- Vercel project in the sixbythree team; deploys `site/` (see vercel.json). Pushing to `main` will deploy production once the Vercel GitHub app has access to the repo; until then deploy with `vercel deploy --prod --scope sixbythree`. Single branch: `main` is what's live.
- six-hq.com/resources is a rewrite in the **portfolio** repo's vercel.json to this project's production URL. Paths are mirrored (this project also serves under /resources/...), so absolute links like /resources/design/data/effects.json work on both domains.

## Structure
```
resources/
  site/resources/index.html                 /resources landing (list of libraries)
  site/resources/design/index.html          the design library page
  site/resources/design/data/effects.json   [{category,name,aka,what,build,added}]
  site/resources/design/data/trends.json    [{title,since,what,effects[],links[{name,url}],added}]
  site/resources/design/data/resources.json [{group,blurb,items[{name,url,note,pick?}]}]
  vercel.json                               outputDirectory: site, cleanUrls
  VERSION, docs/, SESSION_HANDOFF.md
```

## Updating content
- New trend / resource: add an entry to the JSON file. Effect names in a trend's `effects` must match an effect `name` exactly.
- New effect: add it to effects.json, then add its preview: markup in `D` (keyed by slug: lowercase, non-alphanumerics → `-`) and `.d-<slug>` CSS in index.html. Previews read CSS vars `--s` (fake scroll 0..1), `--v` (scroll velocity), `--mx`/`--my` (pointer 0..1); stateful ones get a hook in `H`.
- Local preview: `cd site && python3 -m http.server` → http://localhost:8000/resources/design/

## Private artifact
The original single-file version is still a private claude.ai artifact (https://claude.ai/artifact/98YaXCuBHtDQG8xjZCNcHb). No longer the source of truth.
