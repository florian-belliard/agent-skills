# Replying to an agency or a landlord

For "reply to the agency", or a question about a reply the run prepared (`../run/references/replies.md` says how the run drafts).

## 1. Find the thread

The last Run log rows and the listing's `agent_notes` name it; otherwise search Gmail with Settings › Search › `Human mail query` plus `newer_than:14d`. Several waiting: list them (who, which flat, when) and ask which.

## 2. Where the reply goes

- **Relayed by a portal** (a `reply on <site>: <thread id>` note in the Run log, or their last message is the portal's notification with no person's Reply-To): a mail reply reaches nobody. No Gmail draft: write the reply, show it, and after the ok type it in the site's messaging thread in the browser (they log in; same rules as `SKILL.md` step 5), or give it to them to paste. A mail draft an earlier run left for it: say it would reach nobody and offer to delete it (`delete_draft`).
- **Otherwise, by mail.** The run may have left a draft, which `get_thread` does not show: look with `list_drafts` and `query: to:<their address>` (20 drafts a page: filter, or follow `nextPageToken`), keep the one in this thread and change it with `update_draft`. None: `create_draft` replying to their last message (`replyToMessageId`).

## 3. Fill it

- Short, formal (« vous » in French), in the thread's language, answering exactly what they asked (visit slot, documents, availability).
- Each « [À COMPLÉTER : …] » comes from My application (visits, DossierFacile) or from the user; « [VOTRE NOM] » becomes Settings › User › `Name` (an older page lacks it: the names in My contact details). No placeholder is left in what you show.
- Documents: the DossierFacile link if My file has one; otherwise say the user will send them. Never attach ID or payslips yourself.

## 4. Show, then send on ok

- Show the reply whole. A user who does not read the thread's language sees their last message translated, then the reply with its translation next to it.
- Send it only on an explicit ok (`send_message` with its `draftId`); otherwise leave it in Gmail and say so. After sending, append "Replied on <date>" to the listing's `agent_notes`.
- Test mode: in the conversation only; no draft created or changed.
