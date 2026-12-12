# Spec — Six HQ Resources

## /resources
Landing page listing libraries (Design; "more coming").

## /resources/design
1. **Nav** — Effects · Trends · Inspiration & tools · All resources
2. **Header** — "What's that effect called?", intro, search, live count ("76 effects · 6 trends · updated <latest added date>")
3. **Effects** — category chips + grid. Each card: looping preview, category, name, other names, description, build-with. Search matches all text. Spring scroll lag card has "Try the full demo" → popup with interactive demo (modes, gluiness slider, auto-scroll) and Motion/React + vanilla JS code.
4. **Trends right now** — cards from trends.json: since, title, description, effect buttons (scroll to that effect's card, centered, with a brief orange outline; the grid stays unfiltered), source links.
5. **Inspiration & tools** — groups from resources.json.
6. **Footer** — inspect tip, links to /resources and six-hq.com.

## Behaviour
- Previews animate only while on screen (measured on scroll + every 500ms); cursor previews follow the real pointer on hover; all motion off under prefers-reduced-motion.
- Light/dark via light-dark().
- Data load failure shows a message in the header.
