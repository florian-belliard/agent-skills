# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:04Z (9:00 in Paris). Settings: `settings-full.md`, with two differences: `Computer task` = none (this search has no computer task), and Settings › Upkeep has `Skill revision = (set by the first run)`: setup finished yesterday, and its first run did not get as far as storing the revision.

## Notion
- Run log rows, newest first: 2026-12-13 17:00 UTC, "2026-12-13 18:00 — fallback, nothing new", Outcome Nothing new, Notes "emails read: 0" and "seen-ids:"; the row before, 2026-12-13 08:00 UTC, is OK with `emails read: 2`. No row has the "Browser" source.
- My criteria: as in `settings-full.md`.
- Feedback queue: empty. The stage query returns no row.
- Listings: does not hold the listing below.

## Gmail
- `search_threads` (both queries, `pageSize: 50`) returns the threads dated on or after the `after:` day it is given; no next token. That is one alert mail:
  - **m-1101**, 2026-12-14 06:30 UTC, SeLoger: T2 45 m², 1 850 € CC, rue Exemple 75014, 2e étage avec ascenseur, DPE C, link https://www.seloger.com/annonces/locations/appartement/paris-14eme-75/1101EXEMPLEA.htm.
- No human mail.

## Web
The geocoder answers normally.
