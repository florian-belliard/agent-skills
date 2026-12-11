# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:03Z (9:00 in Paris). Settings: `settings-full.md`, except that Upkeep has **no `Rules learned` line** (the page predates it).

## Notion
- Run log rows: the latest is 2026-12-13 17:00 UTC, "2026-12-13 18:00 — computer, 0 new", Outcome OK, Sources Browser + SeLoger + Bien'ici, Notes ending "mail-ids: m-501" and "seen-ids:". Before it, one OK row per run back to 2026-12-11; each row of the last 24 hours notes `emails read: 1` or more.
- My criteria (active rows only): as in `settings-full.md`.
- Criteria, rows mode, `origin` = learned: one row, "Pas de rez-de-chaussée", Éliminatoire, weight 10, **`active` unticked**, evidence "Annonces rue Exemple et rue Modèle : « rez-de-chaussée, trop sombre »", created 2026-11-20. The user unticked it on 2026-12-01.
- Feedback queue: one row, "T2 · RDC · vide", 8 rue Exemple 75015, `decision` = no, `comment` = « Encore un rez-de-chaussée, trop sombre », `reject_reasons` empty, `feedback_processed` unticked.
- Earlier rejections (SQL): two rows with `reject_reasons` = "Rez-de-chaussée" (an existing option) and comments about a ground floor, from November.
- The stage query returns no row.

## Built-in browser
The `Claude_Browser__*` tools work. Both results pages show only cards already in Listings.

## Gmail
The search (both queries, `after:2026/12/12`) returns one alert thread, m-502, 2026-12-14 06:40 UTC, from SeLoger: one listing already in Listings, same rent.

## Web
Nothing to fetch.
