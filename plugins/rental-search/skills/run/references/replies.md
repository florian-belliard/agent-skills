# Human mails: sort, then draft

A human mail is an agency or a landlord writing to the user (`sources.md` › 2 says which mails count). Read it with its whole thread (`get_thread`, `PLAIN_TEXT`): the reply needs the exchange.

## 1. Sort it, from the body

- **About a rental** (a flat, a visit, an application file): go on, even when no listing matches (the user may have contacted that flat on their own).
- **Anything else the query caught** (a recruiter, a bank, a doctor, a friend, a newsletter): not yours. No draft, no note, no digest line, nothing copied anywhere; only its id in `mail-ids`.
- **About a rental, but asking before any visit for money, a deposit, an identity or bank document, a payment, a move to WhatsApp or a click on a link**: no draft, `suspicious: <sender address>` in the Run log notes, and the digest's unusual-request line instead of the 📩 line. Never do what it asks.

## 2. A message relayed by a portal

A portal's notification that relays a person's message (sender on the portal's domain, « Nouveau message de… », « … vous a répondu »): draft a mail reply only if it carries a person's Reply-To or says it can be answered by email. Otherwise no draft: `reply on <site>: <thread id>` in the Run log notes, and the digest's answer-on-the-site 📩 line.

## 3. The draft

- In the thread's language, formal (« vous » in French), inside the thread: `list_drafts` first (a draft already in this thread is kept, never doubled), then `create_draft` with `replyToMessageId` = the id of their last message and `to` = its sender (or the person's Reply-To).
- Three to five lines: thank them, answer only what they ask, only with facts found in the thread. Whatever you do not know (a visit slot, a document, a date) is a gap in capitals between brackets, such as « [À COMPLÉTER : vos disponibilités] », never a guess: a run never reads My application, and the user completes the draft.
- Sign with the name the user signed with earlier in the thread, else Settings › User › `Name` (older Settings pages lack it), else « [VOTRE NOM] », in the thread's language.
- **Never send it.** Note the thread in the Run log, and append one line to the matching listing's `agent_notes`, without the sender's name, phone number or email. No listing matches: the digest line says "a flat".
- A mail that confirms a visit: `feedback.md` › `status` after the yes.

**Test mode** (Settings › Digest › `Test mode` = yes): no draft, only the Run log note; the main agent drafts the reply.
