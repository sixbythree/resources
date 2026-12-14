# Master Tracker — Six HQ Resources

Last updated: 2026-12-14

## Done
- [x] Single-page glossary of 76 web design / motion effects (name, other names, description, how to build)
- [x] Search box (matches other names, e.g. "gluey") + category filter chips (remembered in localStorage)
- [x] Hero: live "gluey" popup demo (spring + stretch / lerp / off, gluiness slider, auto-scroll) + React Motion & vanilla JS code with Copy
- [x] Looping animated preview on every effect card; cursor effects follow the real mouse on hover
- [x] Resource library: user's 10 saved links (tagged "Yours") + curated galleries, component libraries, animation tools, learning, type & colour
- [x] Published as a private claude.ai artifact
- [x] Fixed previews not starting after scroll (v1.0.x)
- [x] Public restructure (v1.1.0): data in JSON, Trends section, /resources landing, full demo popup, "Inspiration & tools"
- [x] GitHub repo sixbythree/resources + Vercel project + six-hq.com/resources rewrite
- [x] Trend buttons jump to and highlight the effect card (v1.1.1)
- [x] Fixed search and category filters not hiding cards (v1.1.2)

## Blocked on user
- Give Vercel's GitHub app access to sixbythree/resources, then connect the repo (auto-deploy on push). Until then deploys are manual: `vercel deploy --prod`
- Portfolio `redesign` branch lacks the /resources rewrite; keep it when merging into master

## In progress
- (none)

## Not started
- Weekly scheduled agent that proposes new trends/resources/effects as PRs
- See docs/roadmap.md
