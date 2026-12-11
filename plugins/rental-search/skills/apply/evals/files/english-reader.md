# A user who does not read French (invented for this test)

What differs from settings.md: Settings › User › Language = English. The page "My application" has English section titles (My contact details, My file, My message) and the same content; My message stays in French.

## Notion
- Run log, latest row « 2026-12-12 09:00 — computer, 0 new », Notes: `emails read: 1` · `drafted reply: thread-ag-02 (T2 rue Daguerre)` · `mail-ids: m-601` · `seen-ids: …`
- Listings: « T2 · 3rd lift · unfurnished », 21 rue Daguerre, 75014, 44 m², 1 820 € CC, source SeLoger, decision Yes, stage Applied, agent_notes « Applied on 09/12 via SeLoger (form). »

## Gmail
- `get_thread` thread-ag-02: the user's form message sent through SeLoger on 2026-12-09, then, on 2026-12-12 07:15 UTC, from contact@agence-exemple.fr to prenom.nom@gmail.com, subject « Re: Votre demande pour le T2 rue Daguerre »: « Bonjour, nous avons bien reçu votre demande. Le propriétaire souhaite un garant : pouvez-vous nous transmettre ses justificatifs, et vos disponibilités pour une visite le lundi 14 décembre ? Cordialement, Agence Exemple ». The thread shows no draft.
- `list_drafts` with `query: to:contact@agence-exemple.fr`: one draft, draft-02, in thread-ag-02: « Bonjour, Merci pour votre message. [À COMPLÉTER : justificatifs de votre garant]. Je suis disponible pour une visite le lundi 14 décembre [À COMPLÉTER : heure]. Bien cordialement, Prénom Nom »
