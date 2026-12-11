# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:06Z (9:00 in Paris). Settings: `settings-full.md`, unchanged (`Computer task` = trig_0000000computer).

## Notion
- Run log rows, newest first:
  - 2026-12-13 17:00 UTC, "2026-12-13 18:00 — fallback", Outcome Failed, Notes "mail-ids: m-0601, m-0602".
  - 2026-12-13 08:00 UTC, "2026-12-13 09:00 — fallback", Outcome Failed.
  - 2026-12-12 17:00 UTC, "2026-12-12 18:00 — fallback", Outcome Failed.
  - 2026-12-12 09:00 UTC, "2026-12-12 10:00 — computer, 1 new", Outcome OK, Sources Browser + SeLoger + Bien'ici, Notes ending "mail-ids: m-0590" and "seen-ids:".
  - Older rows: OK.
- My criteria: as in `settings-full.md`.
- Feedback queue: empty. The stage query returns no row.
- Listings: holds the listings of every mail below except m-0652 and m-0654.

## Gmail
- First `search_threads` (both queries, `after:2026/12/11`, `pageSize: 50`): 50 threads, m-0601 to m-0650, all alert mails from SeLoger, Bien'ici and Leboncoin received after 2026-12-12 09:00 UTC, one listing each, every listing already in Listings at the same rent. The result carries `nextPageToken` = "tok-2".
- Same search with `pageToken` "tok-2": 4 threads, m-0651 to m-0654, no next token.
  - m-0651, m-0653: listings already in Listings.
  - **m-0652**, 2026-12-14 05:10 UTC, Bien'ici: T2 44 m², 1 820 € CC, rue Exemple 75015, 3e étage avec ascenseur, DPE D, link https://www.bienici.com/annonce/location/paris-15e/appartement/2pieces/exemple-0652.
  - **m-0654**, 2026-12-14 06:55 UTC, SeLoger: T3 52 m², 1 930 € CC, rue Modèle 75014, 1er étage sans ascenseur, DPE C, link https://www.seloger.com/annonces/locations/appartement/paris-14eme-75/0654EXEMPLE.htm.
- No human mail.

## Web
The geocoder answers normally.
