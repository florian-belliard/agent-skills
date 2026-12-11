# What Settings, My application and the tools hold (invented for this test)

No connector is called for real: this file and the scenario file give what each tool returns. A scenario file may change a line: it says so. The clock says 2026-12-12, 10:30 in Paris.

## "Settings — Rental search" (https://www.notion.so/Settings-Rental-search-00000000000000000000000000000001)

Every setup step is ticked. It is the only Settings page found.

- User: Language = French · Name = Prénom Nom · Application language = French · Time zone = Europe/Paris
- Workspace, Views and Schema: complete, with the French names of `../../../setup/references/notion-workspace.md` (FR column), letter for letter.
- Search: City = Paris · Alert address = prenom.nom+location@gmail.com · Application email = prenom.nom@gmail.com · Human mail query = (to:prenom.nom@gmail.com -in:sent -from:(noreply OR no-reply OR alerte OR alertes OR newsletter OR notification) (visite OR dossier OR candidature OR appartement OR logement OR annonce)) OR (from:(seloger.com OR bienici.com OR leboncoin.fr) subject:(message OR répondu OR écrit)) · Sites followed = SeLoger, Bien'ici, Leboncoin
- Digest: Sent to = prenom.nom@gmail.com · Test mode = no
- Runs: Times = 9:00, 18:00 · Computer task = trig_0000000computer · Fallback task = trig_0000000fallback

## "Ma candidature" (My application)

### Mes coordonnées
| Champ | Ce que je mets |
| --- | --- |
| Prénom | Prénom |
| Nom | Nom |
| E-mail | prenom.nom@gmail.com |
| Téléphone | 06 00 00 00 00 |

### Mon dossier
- Qui : seul, CDI depuis 2021 dans une entreprise privée
- Garanties : un garant (un parent), ses justificatifs sont dans le DossierFacile
- DossierFacile : https://www.dossierfacile.logement.gouv.fr/file/exemple-0000
- Visites : en semaine après 18 h, le samedi matin

### Mon message
« Bonjour, [première ligne adaptée à l'annonce]. Je suis en CDI depuis 2021 et je cherche un deux-pièces pour y vivre seul. Mon dossier complet, garant compris, est sur DossierFacile : https://www.dossierfacile.logement.gouv.fr/file/exemple-0000. Je peux visiter en semaine après 18 h ou le samedi matin. Bien cordialement, Prénom Nom »

## Tools in this conversation

Notion and Gmail work. The built-in browser is here, unless the scenario file says otherwise.
