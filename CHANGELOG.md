# CHANGELOG

All notable changes to OxbowTrace are documented here.

---

## [2.4.1] - 2026-05-30

- Fixed a regression where parcel boundary intersections near oxbow lakes were returning misaligned geometry after the EPSG reprojection refactor in 2.4.0 (#1337)
- FEMA flood zone layer (FIRMette overlay) now refreshes correctly when switching between effective and preliminary map panels — this was broken for longer than I'd like to admit
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Overhauled the historical survey ingestion pipeline to support GLO (General Land Office) plat records going back to the 1840s; meander line data from pre-statehood surveys now parses without manual cleanup in most cases (#892)
- Added a cutoff event confidence score to title dispute reports — pulls from USGS streamgage history and NHD high-resolution flowlines to estimate whether a channel shift qualifies as avulsion vs. gradual accretion, which actually matters a lot for title law
- County parcel record sync now handles irregular update schedules from rural assessor offices better; no more silent failures when a county pushes a malformed shapefile
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched an edge case where the riparian boundary calculator would assign acreage to the wrong parcel when a meander cutoff produced an island rather than a true oxbow (#441); this was affecting a small number of delta-region queries but the results were badly wrong when it hit
- Improved export formatting for title examiner reports — chain-of-title blocks now include pre- and post-event legal descriptions side by side instead of buried in separate sections

---

## [2.2.0] - 2025-08-19

- First release with real-time county parcel cross-reference; previously this was a manual import step and honestly everyone hated it
- Added support for multi-event timelines so you can trace a parcel through several successive flood events without rebuilding the query from scratch each time (#609)
- Basemap switcher now includes NAIP aerial imagery alongside the standard USGS topo layers — useful when the survey data and the ground truth are arguing with each other
- General stability improvements and a handful of dependency updates that were long overdue