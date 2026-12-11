# Feedback — turn a "no" into a rule

Done first in every full run, so today's listings are judged with today's rules.

## Who owns what

| Field | Owner | Meaning |
|---|---|---|
| verdict, score | agent | Your reading of the listing |
| decision | **user** | Their call. You only read it. |
| reject_reasons | agent | Hidden from the user's page: they do not fill it. Derive the reasons **only** from what their comment says. It is the countable index behind "same reason twice". |
| comment | **user** | Their words. Never edit it. It weighs more than the tags when they disagree. |
| feedback_processed | agent | Ticked once you have learned from the row |

## Steps

Read "Feedback queue" (view mode): rows with a decision and `feedback_processed` unticked. For each:

1. Derive the reasons from the comment. A reason no option covers: add the option rather than forcing the nearest one. With `notion-update-data-source`, fetch the data source first, then `ALTER COLUMN "<reject_reasons name>" SET MULTI_SELECT(…)` listing every existing option with its colour plus the new one, in the user's language: an option left out is removed from every row. Add it to Settings › Schema › options › reject_reasons too, and say so in your final answer.
2. **One rejection is an opinion; the same reason twice is a rule.** Look at earlier rejections with the same reason (one targeted query, not the whole base). Yes rows are evidence too: what they share tells you what to weigh up.
3. A rule. First check that it is new: a reason listed in Settings › Upkeep › `Rules learned`, or covered by an active criterion or by any Criteria row with `origin` = learned, active or not (one rows-mode query: "My criteria" hides inactive rows), is one the user has or switched off: write nothing, send no line. Otherwise write a row in Criteria, in the user's language: `title`, `detail` (how to judge it from an ad, and what to do when the ad says nothing), `type`, `weight` (deal-breaker 10, otherwise 5), `category` (the closest option), `active` ticked, `origin = learned`, `evidence` (which listings, which words), page icon `icons/target_red`. A deal-breaker only if the user's words are absolute ("never", "no go") and the fact is one an ad states (zone, rent, size, floor, lift, lease type); otherwise a nice-to-have. Then append "<reason> (<date>)" to `Rules learned` (create the line if the page lacks it). The digest carries the 💡 line.
4. Tick `feedback_processed`, and in the same call set the page icon: heart for yes, archive for no (see `notion-access.md` › Writing). For a yes, also set `status = shortlisted` if it is still `new` or empty (with `status_seen` and `status_since`).

Then **date the stages the user moved** (the gate of a scheduled run already did it): query Listings in rows mode with the formula filter `status_changed` = true (not SQL, not a view: view filters cannot read formulas). On each row set `status_since` = today and `status_seen` = the display name of its `status`. Nothing else on those rows. The filter is a property item with `propertyType: "formula"` and a `resultFilter`: a call rejected for its shape is not a refusal, fix it and retry once. Refused for usage: skip it (`notion-access.md`).

**`status` after the yes.** `new` until the user decides, `shortlisted` on their yes, `applied` when `apply` sends, `gone` when the listing is withdrawn. `contacted`, `visit_booked`, `visited`, `won`, `dropped` are the user's; `run` may set `visit_booked` only when an agency email confirms a visit for a listing whose `status` is `applied` or `contacted`, with the digest's 📅 line. Never move it backwards; the one exception is that move from `applied` to `visit_booked`.

**The checkbox is the watermark: never replace it with a date window.** A row is learned once and never re-read, so the queue stays small forever and nothing decided between two runs is lost.

**A decision with no reason is still valid input.** Count it towards patterns, never invent the reason, never nag. Three unexplained rejections with something obvious in common is a question to ask the user, not a rule to write, and never a line in the digest: write it in the Run log notes as `question: …`; `tune` asks it next time the user talks to you.

**Never silently downweight anything.** A filter the user cannot see is a filter they cannot trust.
