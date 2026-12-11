# "Settings — Rental search", as `notion-fetch` returns it (invented for this test)

URL: https://www.notion.so/Settings-Rental-search-00000000000000000000000000000001. Every setup step is ticked. A scenario file may say that a line is missing: then it is not on the page.

## User
- Language = French
- Name = Prénom Nom
- Application language = French
- Time zone = Europe/Paris

## Workspace
- Home page = https://www.notion.so/Recherche-location-00000000000000000000000000000002
- Listings = collection://00000000-0000-0000-0000-000000000003
- Criteria = collection://00000000-0000-0000-0000-000000000004
- Run log = collection://00000000-0000-0000-0000-000000000005
- My application = https://www.notion.so/Ma-candidature-00000000000000000000000000000006

## Views
Every view URL answers in view mode. To decide link = https://www.notion.so/00000000000000000000000000000007?v=00000000000000000000000000000008

## Schema
The French names of `../../../setup/references/notion-workspace.md` (FR column), letter for letter. `run_log`: browser_source = "Browser", agency_source = "Agency sites".

## Search
- City = Paris
- Alert address = prenom.nom+location@gmail.com
- Application email = prenom.nom@gmail.com
- Gmail query = (deliveredto:prenom.nom+location@gmail.com OR to:prenom.nom+location@gmail.com OR label:"Rental search")
- Human mail query = (to:prenom.nom@gmail.com -in:sent -from:(noreply OR no-reply OR alerte OR alertes OR newsletter OR notification) (visite OR dossier OR candidature OR appartement OR logement OR annonce)) OR (from:(seloger.com OR bienici.com OR leboncoin.fr) subject:(message OR répondu OR écrit))
- Sites followed = SeLoger, Bien'ici, Leboncoin
- SeLoger search URL = https://www.seloger.com/classified-search?distributionTypes=Rent&locations=AD08FR13114,AD08FR13115&order=DateDesc
- Bien'ici search URL = https://www.bienici.com/recherche/location/paris-14e-75014,paris-15e-75015/appartement?tri=publication-desc
- Agency sites read directly = none

## Digest
- Sent to = prenom.nom@gmail.com
- Test mode = no

## Runs
- Times = 9:00, 18:00
- Computer task = trig_0000000computer
- Fallback task = trig_0000000fallback

## Upkeep
- Last rules check = 2026-12-10
- Rules learned = (none)
- Rules notes = (none)
- Silent alerts warned = (never)
- Skill revision = 2026-12-11

## Active criteria ("My criteria" view)
| Critère | Type | Poids | Détail |
|---|---|---|---|
| Paris 14e ou 15e | Éliminatoire | 10 | Code postal 75014 ou 75015 |
| Loyer 1 950 € CC maximum | Éliminatoire | 10 | Charges comprises |
| 40 m² minimum | Éliminatoire | 10 | |
| 2 pièces minimum | Éliminatoire | 10 | |
| Ascenseur au-dessus du 2e | Prioritaire | 8 | |
| Lumineux | Souhaité | 5 | |
