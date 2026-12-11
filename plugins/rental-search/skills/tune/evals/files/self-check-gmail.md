# What differs from settings.md (invented for this test)

This search was set up without the built-in browser.

- Settings › Runs: Times = 9:00, 18:00 · Computer task = none · Fallback task = trig_0000000fallback.
- The scheduled-task tools list one task of this search: « Recherche location — secours » (trig_0000000fallback), enabled, approval mode Auto, last started 2026-12-12 08:00 UTC.
- Gmail tools are listed, but every call (`search_threads` included) returns: "Authentication expired: reconnect the Gmail connector."

## Run log ("Latest runs" view), latest first

| Run | Date (UTC) | Outcome | New | Notes |
|---|---|---|---|---|
| 2026-12-12 09:00 — fallback, 0 new | 2026-12-12 08:00 | Failed | 0 | emails read: 0 · mail: not read · mail-ids: · seen-ids: |
| 2026-12-11 18:00 — fallback, 0 new | 2026-12-11 17:00 | Failed | 0 | emails read: 0 · mail: not read · mail-ids: · seen-ids: |
| 2026-12-11 09:00 — fallback, 0 new | 2026-12-11 08:00 | Failed | 0 | emails read: 0 · mail: not read · mail-ids: · seen-ids: |
| 2026-12-10 18:00 — fallback, 1 new | 2026-12-10 17:00 | OK | 1 | emails read: 3 · written: 1 · dropped on Loyer 1 950 € CC maximum: 2 · mail-ids: m-301, m-302, m-303 · seen-ids: … |
| 2026-12-10 09:00 — fallback, nothing new | 2026-12-10 08:00 | Nothing new | 0 | emails read: 0 · seen-ids: … |
| 2026-12-09 18:00 — fallback, 2 new | 2026-12-09 17:00 | OK | 2 | emails read: 4 · written: 2 · suspicious: location.rapide@exemple-mail.com · mail-ids: m-201, m-202, m-203, m-204, m-205 · seen-ids: … |
| 2026-12-09 09:00 — fallback, 1 new | 2026-12-09 08:00 | OK | 1 | emails read: 2 · written: 1 · mail-ids: m-101, m-102 · seen-ids: … |
| 2026-12-08 18:00 — fallback, nothing new | 2026-12-08 17:00 | Nothing new | 0 | emails read: 0 · seen-ids: … |
