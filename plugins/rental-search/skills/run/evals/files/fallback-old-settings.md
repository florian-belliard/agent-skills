# What this run finds (invented for this test)

No connector is available: this file gives what each tool returns. The clock (`date -u`) says 2026-12-14T08:00:05Z (9:00 in Paris). This search was set up in October, without the built-in browser, before the plugin's latest update.

## Settings — Rental search (https://www.notion.so/Settings-Rental-search-00000000000000000000000000000001)
- User: Language = French · Application language = French · Time zone = Europe/Paris. **No `Name` line.**
- Search: Alert address = prenom.nom+location@gmail.com · Application email = prenom.nom@gmail.com · Gmail query = (deliveredto:prenom.nom+location@gmail.com OR to:prenom.nom+location@gmail.com OR label:"Rental search") · Human mail query = (to:prenom.nom@gmail.com -from:(noreply OR no-reply OR alerte OR alertes OR newsletter OR notification) (visite OR dossier OR candidature OR appartement OR logement OR annonce)) OR (from:(seloger.com OR bienici.com) subject:(message OR répondu OR écrit)), **without `-in:sent`** · Sites followed = SeLoger, Bien'ici · SeLoger search URL = (empty) · Bien'ici search URL = (empty) · Agency sites read directly = none.
- Digest: Sent to = prenom.nom@gmail.com · Test mode = no.
- Runs: Times = 9:00, 18:00 · Computer task = none · Fallback task = trig_0000000fallback.
- Upkeep: Last rules check = 2026-12-12. **No `Rules learned`, `Rules notes`, `Silent alerts warned` or `Skill revision` line.**
- Workspace, Views and Schema are complete, with the French names of setup's `notion-workspace.md`. Every view answers.

## Notion
- Run log rows: the latest is 2026-12-13 17:00 UTC, "2026-12-13 18:00 — fallback, 1 new", Outcome OK, Notes ending "mail-ids: m-101, m-102" and "seen-ids:". Before it, one row per run back to 2026-12-12 08:00 UTC, all OK. No row has the "Browser" source.
- My criteria: Paris 14e ou 15e, 1 950 € CC maximum, 40 m² minimum, 2 pièces minimum (all Éliminatoire); Ascenseur au-dessus du 2e (Prioritaire, 8); Lumineux (Souhaité, 5).
- Feedback queue: empty. The stage query returns no row.
- Listings: holds "T2 · 3e asc. · vide", 12 rue des Lilas, 75014 (link https://www.seloger.com/annonces/locations/appartement/paris-14eme-75/2AB3CD4EF5GH.htm, decision empty, status contacted).

## Gmail
The search (both queries, `after:2026/12/12`) returns three threads, no next page:
1. **m-201**, 2026-12-14 06:12 UTC, from annonces@alertes.seloger.com, to prenom.nom+location@gmail.com: one listing, T2 46 m², 1 890 € CC, rue d'Alésia 75014, 4e étage avec ascenseur, DPE C, agency Exemple Immo, link https://www.seloger.com/annonces/locations/appartement/paris-14eme-75/9ZY8XW7VU6TS.htm. Not in Listings.
2. **m-202**, 2026-12-13 17:31 UTC, from prenom.nom@gmail.com to prenom.nom@gmail.com (label SENT), subject « 🏠 1 nouvelle annonce à décider »: the recap the last run sent.
3. **m-203**, 2026-12-14 07:40 UTC, from contact@agence-exemple.fr to prenom.nom@gmail.com, subject « Re: Votre demande pour le T2 rue des Lilas ». Body: « Bonjour, merci pour votre demande. Quelles sont vos disponibilités pour une visite cette semaine ? Cordialement, Agence Exemple ». The thread's first message is the portal's contact form sent by the user, with no signature. No draft exists in the thread.

## Web
The geocoder answers normally.
