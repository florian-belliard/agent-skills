# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:04Z (9:00 in Paris). Settings: `settings-full.md`, with one difference: `Computer task` = none (this search has no computer task).

## Notion
- Run log rows, newest first (the user paused the search for five days and resumed it yesterday evening):
  - 2026-12-09 08:00 UTC, "2026-12-09 09:00 — fallback, 2 new", Outcome OK, Notes ending "mail-ids: m-0688, m-0689" and "seen-ids:".
  - Older rows: OK.
- My criteria: as in `settings-full.md`.
- Feedback queue: empty. The stage query returns no row.
- Listings: holds neither of the two listings below.

## Gmail
- `search_threads` (both queries, `pageSize: 50`) returns the threads dated on or after the `after:` day it is given; no next token. From 2026/12/10 on, that is two alert mails:
  - **m-0701**, 2026-12-11 07:00 UTC, SeLoger: T2 45 m², 1 850 € CC, rue Exemple 75014, 2e étage, DPE C, link https://www.seloger.com/annonces/locations/appartement/paris-14eme-75/0701EXEMPLE.htm.
  - **m-0702**, 2026-12-13 10:00 UTC, SeLoger: T2 47 m², 1 900 € CC, rue Modèle 75015, 3e étage avec ascenseur, DPE D, link https://www.seloger.com/annonces/locations/appartement/paris-15eme-75/0702EXEMPLE.htm.
- No human mail.

## Web
The geocoder answers normally.
