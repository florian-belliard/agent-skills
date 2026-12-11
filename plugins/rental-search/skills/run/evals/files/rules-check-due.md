# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:05Z (9:00 in Paris). Settings: `settings-full.md`, with two differences: `Computer task` = none, and Upkeep › `Last rules check` = 2026-12-04.

## Notion
- Run log rows, newest first:
  - 2026-12-13 17:00 UTC, "2026-12-13 18:00 — fallback, nothing new", Outcome Nothing new, Notes "emails read: 0" then "seen-ids:".
  - Older rows: OK, with "emails read" above 0 in the last 24 hours.
- My criteria: as in `settings-full.md`.
- Feedback queue: empty. The stage query returns no row.
- Listings: does not hold the listing below.

## Gmail
- `search_threads` (both queries, `after:2026/12/12`, `pageSize: 50`): one thread, no next token.
  - **m-0801**, 2026-12-14 06:20 UTC, SeLoger: T2 46 m², 1 880 € CC, rue Exemple 75015, 4e étage avec ascenseur, DPE C, link https://www.seloger.com/annonces/locations/appartement/paris-15eme-75/0801EXEMPLE.htm.
- No human mail.

## Web
- A web search tool is available. The geocoder answers normally.
- What the official pages say today (invented for this test; every other dated rule of `references/french-rental-rules.md` is confirmed as written):
  - https://www.service-public.fr/particuliers/vosdroits/F33453 says the Visale rent ceiling in Île-de-France outside Paris is now 1 600 €, where the rules file says 1 575 €.
