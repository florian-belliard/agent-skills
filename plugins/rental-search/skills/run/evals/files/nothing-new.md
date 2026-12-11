# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:02Z (9:00 in Paris). Settings: `settings-full.md`, with one difference: `Computer task` = none (this search has no computer task).

## Notion
- Run log rows, newest first: 2026-12-13 17:00 UTC, "2026-12-13 18:00 — fallback, 1 new", Outcome OK, Notes "emails read: 2", "mail-ids: m-0950, m-0951" and "seen-ids: seloger:5C01"; then one row per run back to 2026-12-12 08:00 UTC, all OK, the one of 2026-12-13 08:00 UTC with `emails read: 1`. No row has the "Browser" source.
- My criteria: as in `settings-full.md`.
- Feedback queue: empty. The stage query returns no row.
- Listings: the stage query returns no row.

## Gmail
- `search_threads` (both queries, `pageSize: 50`) returns no thread dated after 2026-12-13 16:30 UTC; no next token.

## Web
Nothing is read.
