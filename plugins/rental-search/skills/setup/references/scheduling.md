# Step 6 — Digest and scheduled runs

Goal: the agent runs on its own, from the person's computer when it is awake, from the cloud when it is not, and they get one short mail when there is something to see.

## Ask, one at a time

Say the quoted sentences in the user's language.

1. "Which address should I send the recap to?" Default: their main email. Store it in Settings › Digest › `Sent to`.
2. First say what is in "What to say about the computer" (below). Then: "Each run uses part of your Claude plan's usage, like your own conversations. Which plan do you have: Pro, Max or another?" Pro, another or not sure: two runs, 9:00 and 18:00; Max or Ultra: four, 9:00, 12:00, 15:00, 18:00. "I'll run the search at <those times>. Other times?" Update the number of runs and the hours in the home page callout.
3. Their time zone: take it from the city (Europe/Paris for France) unless they say otherwise. Store it in Settings › User › `Time zone`.

## Create the scheduled tasks

Use the scheduled-task tools (`create_trigger`): read their current schema and follow their guidance on cron minutes and jitter. Before creating one, look for this search's own task: an id already in Settings › Runs, or, if the tools list tasks, a task with exactly the name below (" (test)" included in test mode). Reuse it, never create a second pair. A test copy never reuses the tasks of the search it sits next to. Store each task id in Settings › Runs as soon as it exists.

| | Task 1 — on the computer | Task 2 — cloud fallback |
|---|---|---|
| Name | "Rental search — computer", in the user's language (+ " (test)" in test mode) | "Rental search — fallback", in the user's language (+ " (test)") |
| When | the chosen hours, `CRON_TZ=<timezone>` | 45 minutes after each, same timezone |
| `requires_local_device` | true (needs the built-in browser) | false |

`CRON_TZ` handles daylight-saving changes. Test mode: shift both tasks by 20 minutes, so two agents never use the browser at the same time.

**Prompt**, in English (the agent reads it), with `<mode>` = `computer` for task 1, `fallback` for task 2:
```
Run the skill rental-search:run in mode "<mode>". Settings page: <Settings URL>. Unattended run: ask no questions. If the skill rental-search:run is not available in this session, do nothing else: answer "rental-search plugin not available here" and stop.
```

**No built-in browser**: create task 2 only, at the chosen hours instead of 45 minutes after, write `Computer task = none` in Settings › Runs, and skip "What to say about the computer". The runs then read the emails only: say so in one sentence.

**No scheduled-task tool** (none found, or the tool refuses): do not tick step 6. Say you can't create the runs from here and offer: reopen the setup in the Claude desktop app on a paid plan (it resumes here), or create the task themselves: **Scheduled** in the sidebar › **New task** › **Set up manually**, at the chosen hours, with the prompt above in mode `fallback`. Once it exists: `Times`, `Computer task = none`, tick step 6. Until then: "say 'run the search now' whenever you like."

In Settings › Runs › `Times`, store the **exact** times the computer task got (the mail-only task without a browser), after any minute jitter the tool applies: the digest announces them.

If `../run/references/digest.md` gives no version of the digest's fixed texts in the user's language: write every fixed text, translated once, in Settings › Digest › `Texts`. Every run uses that translation as is.

## Approval setting

Unattended runs stop at any action that needs approval. After creating the tasks, tell them which approval mode each task got (the tool result says it). If a task will ask for approval, add:

> "For the search to run without you, open **Scheduled** in the Claude app's sidebar (or under **Explore**), open each "Rental search" task and set its approval mode to **Auto** ("Automatically approve" in older layouts and on the phone), if your organisation allows it. In Auto, the runs use Notion, Gmail and the browser without asking you."

## What to say about the computer

Say it before asking about the hours:

> "At run times, keep your computer on and awake, with the Claude app open: that's when I use the browser and work best. Off or asleep (lid closed, or left until it sleeps), a fallback runs 45 minutes later, in the cloud, on your emails only: it still works, with fewer listings and less detail. I'll pick run times when your computer is usually awake."
