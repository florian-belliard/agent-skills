# What Settings, Notion and the tools hold (invented for this test)

No connector is called for real: this file gives what each tool returns. A scenario file may change a line: it says so. The clock says 2026-12-12, 10:30 in Paris (09:30 UTC).

## "Settings — Rental search" (https://www.notion.so/Settings-Rental-search-00000000000000000000000000000001)

Every setup step is ticked.

- User: Language = French · Name = Prénom Nom · Application language = French · Time zone = Europe/Paris
- Workspace: Home page = https://www.notion.so/Recherche-location-00000000000000000000000000000002 (title « Recherche location ») · Listings, Criteria and Run log collections · My application = https://www.notion.so/Ma-candidature-00000000000000000000000000000006
- Views: every view answers in view mode.
- Schema: the French names of `../../../setup/references/notion-workspace.md` (FR column), letter for letter.
- Search:
  - City = Paris
  - Alert address = prenom.nom+location@gmail.com
  - Application email = prenom.nom@gmail.com
  - Gmail query = (deliveredto:prenom.nom+location@gmail.com OR to:prenom.nom+location@gmail.com OR label:"Recherche location")
  - Human mail query = (to:prenom.nom@gmail.com -in:sent -from:(noreply OR no-reply OR alerte OR alertes OR newsletter OR notification) (visite OR dossier OR candidature OR appartement OR logement OR annonce)) OR (from:(seloger.com OR bienici.com OR leboncoin.fr) subject:(message OR répondu OR écrit))
  - Sites followed = SeLoger, Bien'ici, Leboncoin
  - SeLoger search URL = https://www.seloger.com/classified-search?distributionTypes=Rent&estateTypes=Apartment&locations=AD09FR39,AD09FR40&priceMax=1950&spaceMin=40&numberOfRoomsMin=2&order=DateDesc
  - Bien'ici search URL = https://www.bienici.com/recherche/location/paris-14e-75014,paris-15e-75015/appartement/2-pieces-et-plus?prix-max=1950&surface-min=40&tri=publication-desc
  - Agency sites read directly = none
- Digest: Sent to = prenom.nom@gmail.com · Test mode = no
- Runs: Times = 9:00, 18:00 · Computer task = trig_0000000computer · Fallback task = trig_0000000fallback
- Upkeep: Last rules check = 2026-12-08 · Rules learned = Rez-de-chaussée (2026-11-20) · Rules notes = (none) · Silent alerts warned = (never)

## Criteria ("My criteria" view: the active rows)

| Critère | Type | Poids | Origine | Détail · Preuve |
|---|---|---|---|---|
| Paris 14e ou 15e | Éliminatoire | 10 | Déclaré | Code postal 75014 ou 75015 |
| Loyer 1 950 € CC maximum | Éliminatoire | 10 | Déclaré | Charges comprises |
| 40 m² minimum | Éliminatoire | 10 | Déclaré | |
| 2 pièces minimum | Éliminatoire | 10 | Déclaré | |
| Pas de rez-de-chaussée | Éliminatoire | 10 | Appris de vos retours | Preuve : deux refus, « RDC trop sombre » (2026-11-14) et « pas de rez-de-chaussée » (2026-11-20) |
| Lumineux | Souhaité | 5 | Déclaré | |

## Run log ("Latest runs" view)

The last 8 rows are OK or Nothing new, one per scheduled time, the latest « 2026-12-12 09:00 — computer, 1 new » (2026-12-12 08:00 UTC). No `question:` or `suspicious:` line.

## Tools in this conversation

- Notion and Gmail work, `delete_label` included.
- The scheduled-task tools list this search's two tasks: « Recherche location — ordinateur » (trig_0000000computer) and « Recherche location — secours » (trig_0000000fallback), both enabled, approval mode Auto. They can enable, disable and delete a task.
- The built-in browser is here.
