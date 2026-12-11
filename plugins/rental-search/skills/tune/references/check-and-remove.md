# Check the search, or remove it

## Is it still running

Read, then answer in plain words: what happened, since when, the one thing to do and where to click.

1. The last 8 Run log rows: date (UTC: convert to the user's `Time zone`), mode, `Outcome`, `New`, Notes. No `Outcome` after 90 minutes: it stopped midway, count it Failed.
2. Settings › Runs (`Times`, task ids), and the tasks themselves if a scheduled-task tool lists them: there, on, waiting for an approval? No such tool, or no id (made by hand): say you could not check them.
3. Gmail: one search with Settings › Search › `Gmail query` and `newer_than:2d`. No Gmail tool here, or the call is refused: Gmail needs reconnecting.

| You find | Meaning, what to do |
|---|---|
| No row since the last time in `Times` (plus the fallback's 45 minutes) | The runs did not start. Under **Scheduled** (sidebar, or under **Explore**): both tasks there and on? Paused: offer to resume. Waiting for an approval: open it, approval mode **Auto** ("Automatically approve" in older layouts). Missing: offer to recreate it (`../setup/references/scheduling.md`). Else: the plan's usage limit (**Settings > Usage**), or a Notion or Gmail tool set to ask each time. A computer that is off does not stop the cloud fallback. |
| Failed or Partial rows | Their Notes say why. `mail: not read`: Gmail could not be read; reconnect it in **Customize > Connectors**. `browser: missing`: the computer run had no built-in browser. `blocked: <site>`: an anti-robot check; its alert mails are still read. `view missing: <label>`: a Notion view was deleted; the runs go on. "SQL quota reached": Notion's allowance; the run went on. `extractor: 0 cards on <site>`: the site changed its page; report it (below). |
| "Nothing new" rows | Nothing came in: normal; no recap is sent then. |
| OK rows with New = 0 | The Notes say which: "duplicate of …", flats already in Notion, normal; "dropped on …", listings that broke a deal-breaker: give the counts, offer to loosen one. |
| `emails read: 0` for a day or more, or that search finds nothing | Alert mails stopped: check Gmail's spam folder (the agent cannot read it), and that each alert still exists on its site. |
| `left for next run: N`, `mail window capped at 3 days`, `skipped: alerts older than 48 h` | Normal: more listings than one run opens, or old mails after a pause. |
| `warned: computer off` | The computer was off or asleep at run time: that run read the emails only. |

Then offer to run a search now as a test (`rental-search:run`, mode `manual`). No cause found, or the fix did not help: offer a problem report for the author (a GitHub issue, which is public, or support@florianbelliard.com): the setup progress, `Times`, `Sites followed`, whether the browser is here, the last 8 Run log rows without `mail-ids` and `seen-ids`; no address, email, link or name.

## Remove everything

Unless they said remove or delete, ask whether a pause is enough. Read Settings and list, with their real names, what setup created; remove it in this order, each step on its own ok:

1. Both scheduled tasks (left behind, they fail at every run and use the plan): delete them by their ids in Settings › Runs; no id, or no tool that deletes: disable what you can and ask them to delete them under **Scheduled**.
2. The alert on each site of `Sites followed`: in the browser, or from their account on the site.
3. The Gmail filter, theirs to delete (in Gmail: gear › See all settings › Filters and Blocked Addresses), then the label named in `Gmail query` (`delete_label`: its mails stay; no such tool: they delete it in Gmail).
4. The plugin, only they can: **Customize > Plugins** › `rental-search` › its menu › **Remove**.
5. Last, the "Rental search" page in Notion, with its databases, My application and Settings: suggest an export first. No tool to delete it: they do it in Notion.

Say what stays: their mails and drafts, the applications sent, their portal accounts, the Notion and Gmail connectors. Never delete a mail, a draft or a sent application. Test mode: only the "(test)" tasks and pages.
