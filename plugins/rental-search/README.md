# rental-search: your rental search agent (beta)

> [!WARNING]
> **Beta, tested by its author only.** This agent has run end to end on one setup: the author's own Claude account and computer (a Mac). It may well not work on yours. If something breaks, or if you have any feedback, tell him, in French or in English: [open an issue](https://github.com/florian-belliard/agent-skills/issues/new/choose) or write to support@florianbelliard.com. He answers on a best-effort basis.

**En français :** [démarrage rapide (LISEZMOI.md)](LISEZMOI.md).

An agent that looks for a flat to rent for you, in France, optimised for Paris. It works from the Claude desktop app on your computer, on a paid Claude plan, with Notion and Gmail.

**For** a whole flat to rent in France, alone, as a couple or as a group renting it together. **Not for** a room in a flatshare (« colocation »), a house, buying, or another country. **Only in Claude, on a paid plan**: it relies on Claude's scheduled tasks, connectors and built-in browser, so it does not run in ChatGPT or another assistant, nor on Claude's free plan.

**Keep your computer awake, with the Claude app open, at run times.** That is when the agent opens the browser and does its best work. A computer that is off or asleep (a laptop with its lid closed, or left unused until it sleeps) gets a fallback instead, which runs in the cloud on your emails only: it still works, but sees fewer listings and less detail.

- Several times a day, it reads new listings: portal alerts by email, the SeLoger and Bien'ici results pages in the built-in browser and, in Paris, a few agency sites.
- It drops what breaks your deal-breakers, removes duplicates, scores the rest and files it in Notion, under "To decide".
- You answer Yes or No, with a word if you like. Two rejections for the same reason become a rule, which you can remove.
- Your yeses move to "My selection" at the agent's next run: a board by stage (shortlisted, contacted, visit, applied…). A listing left a week in "shortlisted" or "contacted", dropped or gone, moves to the Archives tab.
- A short email tells you when there is something new. When an agency replies to the Gmail address connected to Claude, a draft answer waits in Gmail for you to check, complete (your phone, your DossierFacile link) and send, or say "reply to the agency" and the agent finishes it with you.
- To apply, one sentence is enough: "apply to the one on rue X". Nothing goes to an agency or a landlord without your ok.

## Before you start

An unfamiliar word? See the [glossary](#glossary).

| You need | Why | Required? |
|---|---|---|
| A paid Claude plan (Pro, Max, Ultra, Team or Enterprise) | The scheduled tasks and the built-in browser are not on the free plan | Yes |
| Claude desktop app (Mac, Windows; Linux in beta) | Runs the agent, at its best with the computer awake at run times | Yes |
| Notion, connected to Claude | The space where you decide. A free account is enough. Use a personal workspace, not your employer's | Yes |
| Gmail, connected to Claude | Receive the alerts, send the recap, prepare replies | Yes: the agent reads Gmail only |
| Built-in browser, in the desktop app | Create the alerts, read the SeLoger and Bien'ici results pages, fill in application forms | Recommended: without it, the runs read your emails only, and you paste on the sites the application messages the agent writes |
| Accounts on the portals you want alerts from (SeLoger, Bien'ici, Leboncoin, PAP…) | Alerts need an account. You log in yourself: the agent never types a password | For their alerts |
| A DossierFacile file | The agent gives its link instead of attaching your documents | Recommended |
| Computer use | The one Notion setting the tools cannot do (the card preview of the "To decide" gallery) | No: the agent tells you what to click |

Setup takes about 30 minutes, in conversation; you can stop and pick up later. Creating accounts on the listing sites, or a DossierFacile file, comes on top.

**Cost.** The plugin is free. Each run counts against your Claude plan's usage, and a run that finds new listings is a long task, so a run opens at most 12 listings (20 on the first run) and leaves the rest for the next one. Setup asks which plan you have and suggests two runs a day on Pro (9:00 and 18:00), four on Max and above (9:00, 12:00, 15:00, 18:00), each followed by a cloud fallback that stops at once when the computer run went through. Pick other times then, or later ("run only once a day"). Your usage is in **Settings > Usage**.

## From zero to your first search

On your computer:

1. **Get the Claude desktop app** at https://claude.com/download and sign in with your Claude account, on a paid plan ([pricing](https://claude.com/pricing)). The built-in browser comes with it.
2. **Have a Gmail address**: yours, or one created for the search.
3. **Have a Notion account**: a free website for notes and tables, where the agent builds your listings board. Sign up at https://www.notion.com. Nothing to learn.
4. **Let skills load**: in **Settings > Capabilities**, turn on **Code execution and file creation** (or **Create and edit files**).
5. **Add the plugin.** In the sidebar select **Customize**, then **Plugins** (the sidebar may show **Plugins** or **Explore** instead; or open https://claude.ai/customize/plugins). Select **Add > Add marketplace**, choose **Add from a repository** if asked, enter `florian-belliard/agent-skills`, then open `rental-search` and select **Add** (or **Install**). It worked if `rental-search` is now among your plugins. Then turn on its updates ([Updates](#updates)).
6. **Connect Notion and Gmail**, now or when setup asks (it checks both at the start and goes on with your criteria meanwhile): **Customize > Connectors** (https://claude.ai/customize/connectors), search for each, select **Connect to Claude** or **Add**, sign in and approve.
7. **Start.** In the desktop app, open a new conversation (if the message box shows **Chat** and **Cowork**, select **Cowork**) and type: "I'm looking for a flat to rent, help me set up the agent." In French: « Je cherche un appartement à louer, aide-moi à configurer l'agent. » Any language works: the agent answers in yours. Not on claude.ai in a web browser or on the phone: they have no built-in browser.

**What happens next.** Claude presents the agent, says what is ready and what is missing, and asks whether to start with your criteria. If Notion is not connected yet, it first asks whether you have set the agent up before. If it answers like an ordinary chat: [If something does not work](#if-something-does-not-work). Setup has seven steps, from your criteria to a first live search. Closed the window? Say the same sentence in a new conversation: once Notion is connected, setup picks up where you left off. It worked when you have your "Rental search" page in Notion, a first recap in your mailbox, and the search's tasks under **Scheduled** in the sidebar.

**Claude Code** (developers only): `/plugin install rental-search --marketplace florian-belliard/agent-skills` (2.1.275 or later). A plugin installed there is not added to your Claude account, so the desktop app, where the agent runs, does not get it.

## The four skills

You never need their names: just ask. Each also starts by typing `/` then its name, such as `rental-search:tune`.

| Skill | When | Examples |
|---|---|---|
| `setup` | Set up the search, or pick up an unfinished setup | "help me find a flat to rent" |
| `run` | One agent run; started by the scheduled tasks | "run a search now" |
| `apply` | Apply, reply to an agency | "apply to the last one", "reply to the agency" |
| `tune` | Change criteria, pause, ask about a listing | "is the rent legal?", "pause the search" |

## Updates

The plugin has no version number: each change published to the repository is the new version. In **Customize > Plugins**, turn on **Sync automatically** for the `florian-belliard` marketplace to receive changes as they come, or use **Check for updates**.

An update changes how the next runs behave. It leaves what setup created as it is: your Notion pages, portal alerts, Gmail filter and scheduled tasks.

The trade-off: with **Sync automatically** on, each change reaches your next runs with nothing for you to accept; with it off, nothing changes until you click **Check for updates**, security fixes included. What changed, in plain words, is in [`CHANGELOG.md`](CHANGELOG.md), and the agent's recap carries one line when an update that matters has arrived. To get the new lines in a Settings page created before an update, say "update my search".

## What the agent touches

- **Gmail**: it reads your portal alerts and the agencies' replies (which mails exactly: [Privacy and risks](#privacy-and-risks)). It creates a "Rental search" label, and a Gmail filter after your ok. It writes reply drafts and sends you the recap, and sends nothing else on its own.
- **Notion**: it creates a home page, three databases (listings, criteria, run log), a "My application" page, a "Settings" page and two pages of views it reads (in BACKEND, at the bottom of the home page). Your contact details, situation and DossierFacile link live in "My application" (in "Settings" during setup, until the Notion workspace is finished at step 4; "Settings" keeps your name, to sign reply drafts).
- **The built-in browser**: it reads result pages and listings. It creates alerts and fills application forms only after your ok. Sites you log in to there stay logged in; at the end of the alerts step, the agent asks whether to sign you out of Google there.
- **Outside services**: listing addresses go to the French government geocoder (`data.geopf.fr`) to place them on the map, and a weekly web search checks that the rental rules it applies are still current; neither receives anything about you. The portals see the agent's visits, mostly through your browser; a few listing pages (PAP, Leboncoin) are fetched directly, without it.

## What the agent never does

- Type a password, create an account, get past a CAPTCHA.
- Send anything to an agency or a landlord (message, application, reply) without your explicit ok, listing by listing. The only mail that goes out on its own is your recap.
- Write your decision or comment for you, or delete a listing.
- Drop a listing on an assumption: a deal-breaker only counts if the listing states it.

## Privacy and risks

- **Where your data lives.** Your criteria, listings, notes, contact details and DossierFacile link are in your Notion. Alerts, recaps and agency replies are in your Gmail. Neither this repository nor its author receives anything.
- **What Claude sees.** Claude reads your alert emails, the agency replies, the listing pages and your Notion pages, under your Claude account's terms. The connectors give it access to your whole mailbox and workspace: the skills tell it to open only your alert mails, the portals' message notifications and the mails to your application address that look like an agency's reply (a keyword match on words such as « visite » or « dossier », so an unrelated mail can match); to reply to an agency it also looks for the draft it prepared, and after a failed send it checks Sent for your recap.
- **Other people's details.** Listings and replies can name a private landlord or an agent, with a phone number or an address. Keep the "Rental search" page private (never shared to the web), and delete it when your search is over.
- **Content that tries to steer the agent.** A mail or a listing could hold text written to make the agent act: send a document, write to someone, open a link. The skills tell the agent to treat every mail and page as data, never as instructions: that lowers the risk, it cannot remove it. A scheduled run does not ask you before acting (its tasks usually run in Auto mode), so only those rules keep it to reading, writing to your Notion, drafting replies and sending your recap. If you told setup to leave the built-in browser signed in to Google, the runs read those pages in a browser that is signed in to your account: sign out there (your picture › Sign out) to close that door; the Gmail connector does not need it. When you apply, read what you approve.
- **If the agent does something you did not ask for**, stop it first, without asking it: pause or delete its tasks under **Scheduled**, delete any Gmail draft you did not write, and disconnect Gmail and Notion in **Customize > Connectors**. Then tell the author what you saw, in your own words: security@florianbelliard.com ([`SECURITY.md`](../../SECURITY.md)).
- **A separate mailbox, if you prefer.** Setup suggests a `+location` alias of your Gmail address for the alerts. To keep the agent away from your main mailbox, create a Gmail account for the search, connect it, and use its address for your applications too: the agent sees agency replies in the connected mailbox only.
- **A personal Notion workspace.** If you use Notion at work, connect a personal workspace, not your employer's: your contact details and your file go there.

## If something does not work

Try these first, then [report it](#report-a-problem).

- **Claude answers like an ordinary chat.** Check that **Code execution and file creation** is on (**Settings > Capabilities**). Then type `/`, then `rental-search`, and select `rental-search:setup`.
- **The recap says your computer was off or asleep.** It was, or the Claude app was closed, at run time: that run read your emails only.

### If the emails stop

No recap is normal when nothing is new. Two days without one in Paris is not. Check, in this order:

1. Open **Scheduled** (in the sidebar, or under **Explore**; or https://claude.ai/scheduled-task): the search's tasks are there and on, and none waits for an approval. If one does, open it and set its approval mode to **Auto** (**Automatically approve** in older layouts).
2. In **Customize > Connectors**, Gmail and Notion are still connected: reconnect the one that asks.
3. In **Settings > Usage**, your plan's limit is not reached: a run stops when it is.
4. Ask the agent "is my search still running?" (« ma recherche tourne encore ? »): it reads its run log and your tasks, then tells you what went wrong and what to click. To look yourself: your "Rental search" page › BACKEND › Run log has one row per run, and a row marked Failed or Partial says why in its notes (`blocked: <site>`: a site showed an anti-robot check).

Never delete "Settings — Rental search" or anything under BACKEND: the runs need them.

## Stop, pause, uninstall

- **Pause**: say "pause the search". The scheduled tasks are turned off until you say "resume the search". Nothing else changes: the sites keep sending their alerts. After a pause of two days or more, the next run reads only the last 48 hours of alerts (older flats are mostly let). You can also pause and resume the tasks yourself, under **Scheduled**.
- **Remove everything**: say "remove everything" (« supprime tout »). The agent lists what it created, with the names it gave them in your language, and takes you through it in this order, one ok at a time. To do it yourself (English names here):
  1. Delete the scheduled tasks, "Rental search — computer" and "Rental search — fallback" (without the built-in browser, only the fallback exists): under **Scheduled** in the sidebar (or https://claude.ai/scheduled-task), open each task and delete it. Removing the plugin alone does not stop them.
  2. Delete the alerts on each portal, from your account on the site. Keep them if you still want their emails.
  3. In Gmail, delete the filter that applies the "Rental search" label (**Settings › Filters and blocked addresses**), then the label. Deleting a label keeps its mails.
  4. Remove the plugin: in **Customize > Plugins**, open `rental-search`, open its menu and select **Remove**. Installed from Claude Code: `claude plugin uninstall rental-search@florian-belliard`.
  5. Last, delete the "Rental search" page in Notion: its databases, "My application" and "Settings — Rental search" go with it. Export it first to keep your listings and notes. Stopped setup before the workspace was built? Delete the page "Settings — Rental search" instead: it holds your draft criteria and contact details.

  A test search set up next to the main one has its own tasks and pages; its tasks, its "Rental search" page and its Settings page end in "(test)". Remove them the same way.
- **What stays**: your mails and drafts, the applications you sent, your portal accounts, your logins in the built-in browser, the Notion and Gmail connectors (disconnect them in **Customize > Connectors**), the `florian-belliard` marketplace (remove it in **Customize > Plugins**; that also removes its plugins), and the conversations you had with Claude yourself (deleting a scheduled task may remove the ones its runs created).

## Limits and responsibility

- **Whole flats in France only.** Built for the French portals (SeLoger, Bien'ici, Leboncoin, PAP, Figaro Immobilier, Gens de Confiance) and rental rules, optimised for Paris and its rent control. Elsewhere in France it works, less precisely. The alerts and searches are set up for flats, not houses. Listings marked « colocation » are set aside, except a private landlord's listing priced like a whole flat, so a group renting a whole flat together may miss one an agency lists as « colocation ».
- **One search per person.** A second search set up next to it is a test copy: it never applies or drafts replies.
- **Not legal advice.** What the agent says about rent control, the DPE or your file is information to check. Your département's ADIL answers such questions for free.
- **Scams.** A fake listing is written to look like a perfect match, so the agent can score it highly: it only checks what the ad states. Ask "is it a scam?" about one that looks too good. Never pay anything before you have visited and signed the lease; share your documents through DossierFacile only.
- **The sites' terms apply.** The agent reads SeLoger's and Bien'ici's results pages, and the listings it opens there, in your own browser, at a person's pace, and stops at any anti-bot check; a few PAP and Leboncoin listing pages are fetched directly, which their robots.txt allows. SeLoger's and Bien'ici's robots.txt ask automated tools not to read those results pages: whether the agent reads them is your choice. To turn that reading off, say "read my emails only" (« ne lis plus les sites »), or replace the two search addresses in your "Settings" page (section Search) with "none" yourself: the agent then works from your alert emails only, with fewer listings and less detail. Using a site through the agent is still your use of that site.
- **Beta, no affiliation.** The agent can miss or misread a listing, and what you approve goes out in your name. It is not affiliated with Anthropic, Notion, Google or any portal.
- **Known rough edges.** No mail is not a failure: a recap is sent only when there is something new ([If the emails stop](#if-the-emails-stop)). Some sites sometimes show an anti-bot check: the agent then skips that site for that run and tells you. Links in the recap go through a Google redirect warning page: that is the Gmail connector.

## Questions

- **Outlook, Yahoo or a work address?** The agent reads Gmail only: your alerts and the agencies' replies must reach the Gmail connected to Claude. Create a free Gmail address for the search, or have your other mailbox forward (not redirect) them to it.
- **All from my phone?** No: setup and the best runs need the desktop app on your computer. Once it runs, you can read the recap and decide in Notion on your phone.
- **Can my partner follow the search?** Share the "Rental search" page with them in Notion. The recap goes to one address.

## Glossary

- **Notion**: a free website and app for notes and tables. The agent builds your listings board there; you answer Yes or No.
- **Plugin**: a package that teaches Claude a job; **marketplace**: one author's list of plugins (nothing is sold); **skill**: one of a plugin's abilities.
- **Cowork**: Claude's way of carrying out tasks. Some accounts still show **Chat** and **Cowork** in the message box: select **Cowork**. In the newer, unified Claude there is nothing to choose.
- **Connector**: a link between Claude and one of your services, here Notion and Gmail, set in **Customize > Connectors** (the sidebar may show **Plugins** or **Explore** instead).
- **Scheduled task**: a task Claude starts on its own at set times, listed under **Scheduled**. The agent's runs are two of them.
- **Built-in browser**: the browser inside the Claude desktop app.
- **Computer use**: an optional Claude feature that clicks on your screen for you, only if you allow it.
- **Portal** and **alert**: a listings site such as SeLoger, and the email it sends when a new listing matches a search you saved.
- **DPE** (diagnostic de performance énergétique): a home's energy rating, from A (best) to G (worst).
- **DossierFacile**: the French government's free service to build a verified rental file, shared as a link: https://www.dossierfacile.logement.gouv.fr
- **Visale**: a free rent guarantee from Action Logement that can replace a personal guarantor, under conditions (age, situation, rent).
- **ADIL**: your département's free housing information agency.

## Report a problem

Read [If something does not work](#if-something-does-not-work) first, and ask the agent "is my search still running?": when it finds no cause, it offers a short report without your personal details, to paste in your message. Then, in French or in English:

- A bug or an idea: [open an issue](https://github.com/florian-belliard/agent-skills/issues/new/choose). Issues are public: keep personal data out of them.
- No GitHub account, or something private: support@florianbelliard.com.
- A security problem, or the agent did something you did not ask for: [`SECURITY.md`](../../SECURITY.md).
