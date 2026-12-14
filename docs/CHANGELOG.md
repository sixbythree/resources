# Changelog

All notable changes to Six HQ Resources. Versions follow semver; see the VERSION file.

## [1.1.2] — 2026-12-14
### Fixed
- Search and category filters now hide non-matching effect cards (the cards' `display:flex` was overriding the `hidden` attribute, so only the count changed)

## [1.1.1] — 2026-12-12
### Fixed
- Trend effect buttons now scroll to that effect's card and highlight it, instead of filtering the grid and jumping near the top of the page

## [1.1.0] — 2026-12-11
Public version for six-hq.com/resources/design.

### Added
- Trends section (data/trends.json): six current trends, each linking to the effects behind it
- /resources landing page listing the libraries
- Spring scroll lag card opens the full interactive demo in a popup

### Changed
- Effects, links and trends moved out of the page into JSON files under site/resources/design/data/
- Personal "gluey popup" intro removed; bottom section renamed "Inspiration & tools"; "Yours" tags removed (kept as `pick` in the data); private Google Drive link removed
- Previews now start reliably after scrolling (measured visibility instead of IntersectionObserver)

## [1.0.0] — 2026-12-11
Baseline release: published as a private claude.ai artifact.

### Added
- Glossary of 76 web design and motion effects across 9 categories, each with its proper name, other names, a description and how to build it
- Search that matches everyday words (e.g. "gluey", "blobby") and category filter chips
- Hero answering the "gluey popup" question (spring-based scroll lag + squash & stretch): live demo with modes, a gluiness slider and auto-scroll, plus Motion/React and vanilla JS code with Copy
- Looping animated preview on every effect card; cursor effects follow the mouse on hover; previews pause off-screen and respect reduced motion
- Resource library: the user's 10 saved links plus curated inspiration galleries, component libraries, animation tools, learning, and type & colour links
