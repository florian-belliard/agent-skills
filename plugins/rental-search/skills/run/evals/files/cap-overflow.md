# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:04Z (9:00 in Paris). Settings: `settings-full.md`, unchanged.

## Notion
- Run log rows: the latest is 2026-12-13 17:00 UTC, "2026-12-13 18:00 — computer, 2 new", Outcome OK, Sources Browser + SeLoger + Bien'ici, Notes "emails read: 3", then "mail-ids: m-401, m-402, m-403" and "seen-ids: seloger:3AA1, seloger:3AA2". Before it, one OK row per run back to 2026-12-11; each row of the last 24 hours notes `emails read: 2` or more. No row without an `Outcome`.
- My criteria: as in `settings-full.md`.
- Feedback queue: empty. The stage query returns no row.
- Listings: holds none of the 30 SeLoger listings below.

## Built-in browser
The `Claude_Browser__*` tools work.
- **SeLoger results page 1**: 30 cards, all new (none in Listings or in a `seen-ids` line), newest first, keys seloger:4B01 to seloger:4B30. 11 of them break a deal-breaker on the card (rent above 1 950 € CC, or under 40 m²). The 19 others (seloger:4B01, 4B02, 4B04, 4B05, 4B07, 4B08, 4B10, 4B11, 4B13, 4B14, 4B16, 4B17, 4B19, 4B20, 4B22, 4B23, 4B25, 4B27, 4B29) pass. A page 2 exists.
- **Bien'ici results page**: 24 cards, all in Listings already.
- Each SeLoger detail page opens normally: a 2-room flat in 75014 or 75015, 41 to 55 m², 1 600 to 1 940 € CC, floor and DPE stated, no scam signal.

## Gmail
The search (both queries, `after:2026/12/12`) returns no thread received after T.

## Web
The geocoder answers normally.
