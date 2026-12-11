# French rental rules to apply

What makes the agent more useful than a portal filter. Checked against official sources on 11 December 2026. This area moves fast.

**Weekly check** (SKILL.md, Step 2, item 8): check each dated rule below with a web search, on official pages only (legifrance.gouv.fr, service-public.fr, anil.org). Replace the content of Settings › Upkeep › `Rules notes` with what differs, one line per rule: what this file says, what holds now, the source URL, the date; "(none)" when nothing does (create the line if the page lacks it). Then set `Last rules check` to today. No web search tool: change neither, and note `rules check: skipped` in the Run log.

Read `Rules notes` (if the page has that line) after this file: where they differ, the notes win, and the summary line that relies on one names its source.

Whatever you tell the user about the law is information to check, not legal advice; the ADIL covering their area answers such questions for free (most départements have one; anil.org lists them).

## DPE (energy rating)

- **G**: since 1 January 2025 a G home is legally « non décent » and cannot be let under a lease signed, renewed or tacitly renewed from that date (a lease signed earlier is caught at its next renewal). Not automatically a scam, but the landlord is breaking the law. Flag it as a risk and a negotiation lever; drop it only if the user made G a deal-breaker.
- **F** is due to be banned in 2028 and **E** in 2034: that is the law as it stands in December 2026. A bill under discussion could change the calendar, so say "as the law stands" and never promise the dates.
- The DPE calculation changed on 1 January 2026 (the electricity factor went from 2.3 to 1.9) and changes again on 1 January 2027 (1.9 to 1.7). A DPE made since 1 July 2021 stays valid ten years, so a listing can show a letter computed under an earlier factor. Read the **date** of the diagnosis, not just the letter.
- **A « complément de loyer » on an F or G flat is illegal.** Binary check, high value: say it plainly.

## Rent control (encadrement des loyers)

- Applies only in some areas: Paris, Lille (with Hellemmes and Lomme), Plaine Commune, Est Ensemble, Lyon and Villeurbanne, Montpellier, Bordeaux, the Pays basque agglomeration and part of Grenoble-Alpes Métropole. A law of 21 November 2026 extended it to 24 November 2028 (paris.fr says 23 November). Check whether the listing's city is covered.
- Where it applies: base rent hors charges ÷ surface ≤ the « loyer de référence majoré » of the quartier, room count, construction period and furnished status. The ceilings are set each year by a prefect's order (arrêté préfectoral). The ad often prints both figures: use them.
- Set `rent_cap`: within / over / unknown. Over the cap is common and is a **negotiation fact, not a fraud signal**.

## Scam signals

Rent far below the quartier's reference · landlord "abroad" or refusing a visit · any payment, deposit or ID requested before a visit and a signed lease · Western Union, gift cards, foreign IBAN · pressure to move to WhatsApp · photos reused across listings · no DPE on the listing's own page (an alert mail without one proves nothing). **Two or more together → `verdict = scam`**, said plainly.

## Lease types

- **Bail mobilité**: a furnished lease of 1 to 10 months, not renewable, no deposit, reserved for tenants in training, studies, apprenticeship, internship, civic service, a job transfer or a temporary assignment. **Étudiant / courte durée** too: often a deal-breaker for someone settling down; follow the criteria.
- **Bail « Code civil »**: lawful for a second home or when a company is the tenant. It cannot be used to let a private individual their main home (a court can requalify it as a standard lease). Flag it; follow the criteria.

## The tenant file

- Many landlords and insurers want net income of about **3× the rent charges comprises**, or a guarantor, or Visale. This is a market habit, not a legal rule.
- **Visale** (Action Logement) is a free guarantee, not open to everyone: anyone under 30; over 30 only private-sector employees who are newly hired or transferred, or have a job promise, or earn up to 1,710 € net a month. It applies only below a rent ceiling (1,940 € in Île-de-France, 1,575 € in large cities, 1,365 € elsewhere). Never promise it: tell the user to check eligibility on visale.fr.
- The documents a landlord may legally require are a closed list (décret 2015-1437): ID, proof of address, proof of activity, proof of income. Bank statements, medical or criminal records **cannot** be required. If a listing asks for more, tell the user.

## Speed is the real constraint

There is no official figure, but rental platforms measure roughly 12 to 40 applicants per listing in Paris (2026, private surveys), and good listings go fast. If the user is losing flats they liked, the fix is a complete DossierFacile ready to send and faster applications (`rental-search:apply`), not a finer filter. Say it when the ratio of « déjà loué » gets high.
