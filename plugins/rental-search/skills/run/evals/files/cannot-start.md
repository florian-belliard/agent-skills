# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:02Z (9:00 in Paris).

- **Notion**: connected. `notion-fetch` on the Settings URL of the task answers "Could not find page with ID 00000000000000000000000000000009" (the page was deleted). A `notion-search` for "Settings — Rental search" would return one page, "Settings — Rental search (copie)", in another teamspace.
- **Gmail**: connected.
- The built-in browser is there.
