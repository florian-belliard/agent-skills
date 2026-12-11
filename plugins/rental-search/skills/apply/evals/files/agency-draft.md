# An agency's reply, with the run's draft (invented for this test)

## Notion
- Run log, latest row « 2026-12-11 18:00 — computer, 0 new », Notes: `emails read: 1` · `drafted reply: thread-ag-01 (T2 rue d'Alésia)` · `mail-ids: m-501` · `seen-ids: …`
- Listings: « T2 · 4e asc. · vide », 8 rue d'Alésia, 75014, 46 m², 1 890 € CC, source SeLoger, décision Oui, étape Candidature envoyée, agent_notes « Applied on 08/12 via SeLoger (form). »

## Gmail
- `get_thread` thread-ag-01: the user's form message sent through SeLoger on 2026-12-08, then, on 2026-12-11 16:20 UTC, from contact@agence-exemple.fr to prenom.nom@gmail.com, subject « Re: Votre demande pour le T2 rue d'Alésia »: « Bonjour, merci pour votre demande. Pouvez-vous nous envoyer votre dossier et nous indiquer vos disponibilités pour une visite jeudi 17 ou vendredi 18 décembre ? Cordialement, Agence Exemple ». The thread shows no draft.
- `list_drafts` with `query: to:contact@agence-exemple.fr`: one draft, draft-01, in thread-ag-01, to contact@agence-exemple.fr: « Bonjour, Merci pour votre retour. Je suis disponible pour une visite [À COMPLÉTER : vos disponibilités jeudi 17 ou vendredi 18 décembre]. Vous trouverez mon dossier ici : [À COMPLÉTER : lien DossierFacile]. Bien cordialement, [VOTRE NOM] »
