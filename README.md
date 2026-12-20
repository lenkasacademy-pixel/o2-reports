# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).
The month is complete and every day is settled.

## What it shows

- Amount spent, calls placed, and how many calls lasted 20s / 60s.
- A duration funnel: placed → 20s+ → 60s+, with the true cost of each.
- Daily spend split by campaign (stacked bars), calls placed (solid line) and
  calls over 20s (dashed line).
- A day-by-day matrix of **which campaign each call came from**.
- Per-campaign totals including cost per 20-second call.
- A **Yesterday** card (the last complete day) with that day's billed amount,
  calls, 20s calls and cost per call, broken out by campaign.

## Snapshot

Frozen **20 Dec 2026, 8:00 am IST**, covering the **complete month, 4-30 Sep**.
September closed long ago, so there is no part-day and **no day is excluded** -
`SNAP_DAY` is deliberately empty and every figure on the page is final.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**This refresh closed the month out.** The previous cut stopped at 28 Sep and
carried the 29th as a live part-day (Rs 71.22, 3 calls). Both remaining days have
since settled in full, and Meta also revised the 28th up by Rs 4.53:

| | published 4-28 | final 4-30 |
|---|---|---|
| Ad spend | Rs 28,994.36 | **Rs 31,099.61** |
| Calls placed | 399 | **437** |
| Cost per call placed | Rs 51.08 | **Rs 51.46** |
| ...excluding Lipoma | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 203.83 | **Rs 214.17** |
| ...excluding Lipoma | Rs 213.69 | **Rs 226.13** |
| Lasted 20s / 60s | 100 / 46 | **105 / 47** |

**The two closing days were dear on duration, and that is the whole move.**
29 Sep settled at Rs 1,056.20 for 20 calls (Rs 52.81) and 30 Sep at Rs 1,044.52
for 18 calls (Rs 58.03) - both ordinary on cost per call placed. But between them
they produced only **3 calls over twenty seconds and 1 over sixty**, so the
20-second rate rose Rs 203.83 -> Rs 214.17 and the 60-second rate Rs 443.08 ->
Rs 478.47. Pain Management's 30 Sep returned no `click_to_call_native_20s_*` key
at all: 5 calls, none of which held twenty seconds.

**Final per-campaign standings (whole month, ex-GST).**

| Campaign | Spend | Calls | Each | 20s+ | per 20s | 60s+ |
|---|---|---|---|---|---|---|
| Pain Management | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 | 32 |
| Lipoma Removal | Rs 3,493.24 | 102 | **Rs 34.25** | 21 | Rs 166.34 | 6 |
| Endoscopy | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 | 4 |
| Autism | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 | 4 |
| Kukatpally (one-day test) | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 | 1 |

**Lipoma finished cheapest per call placed and per 20-second call**, on both
counts by a wide margin, having run only nine days. **Pain Management is the only
campaign Meta still reports ACTIVE** (`LIVE` is now just index 4; Lipoma, Autism
and Endoscopy are all PAUSED).

**Out of scope, but worth knowing: the account kept delivering into October.**
It spent on 1-2 Oct and again 6-24 Oct, then stopped; nothing since 24 Oct. That
is roughly Rs 19,000 of further spend this report does not cover, because the
scope fixed here is September only. Extending it is a client decision, not a
refresh - if asked, add October as a second tab rather than widening the month.

**18 September was a near-total stop** - the whole account spent Rs 6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal on either side of it.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44 each
- unchanged, and confirmed again on this pull. Meta also reports how far each
went: 27 first replies, 13 conversations past one message, 5 past three. None of
that is on the page; the `DAILY` row format has no field for messaging depth.

Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic and the NRI + Bengaluru campaign optimised for WhatsApp conversations, so
both sit outside every per-call figure.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still accruing**,
and `YDAY` the last complete day, which is what the Yesterday card reads. Both are
plain constants — move them together on every refresh, or the card will silently
show a stale day.

**With September closed, `SNAP_DAY` is the empty string.** No row matches it, so
nothing is held out of the headline and nothing is tagged "so far"; the Yesterday
card retitles itself "Last day of the month" and says the month is final. Set it
back to a real date only if this report is ever pointed at a live month again.

## Refreshing

`DAILY` rows are
`[campIdx, "YYYY-MM-DD", spend, placed, calls20s, calls60s, tapped, impressions, reach, linkClicks]`.

Pull with Meta MCP `ads_get_ad_entities`, `level: "campaign"`, `time_increment: "1"`.

- **Calls placed** come from `results` where the indicator is
  `actions:click_to_call_native_call_placed`. There is no queryable `calls` field.
- **20s and 60s counts are not directly queryable either.** They are derived from
  `cost_per_action_type`: `spend ÷ cost_per_action_type:click_to_call_native_20s_call_connect`
  (and `_60s_`). Each division lands on a whole number — if one does not, something
  is wrong, so assert that. Cross-check by running the same query without
  `time_increment` and confirming the per-campaign period totals match the sum of days.
- `cost_per_action_type:click_to_call_call_confirm` gives taps-to-call (`tapped`).
  It is attributed on its own schedule, so per-day it can exceed or trail calls
  placed; only the period total is comparable. The page does not display it.
- A day with spend but no `click_to_call_native_*` entry genuinely had none. A day
  with **zero spend** (delayed attribution, e.g. 6 Sep) yields no derivable
  durations — record 0 and treat it as unknown, not as a real zero.
- The account returns a row for every campaign × every day, almost all empty; keep
  only rows with spend, calls or impressions. `filtering` on `amount_spent > 0` is
  silently ignored alongside `time_increment` — filter locally.
- Recent days keep settling for ~48h; re-pull the whole month rather than appending.
- `CAMPS` order must not be reshuffled; `DAILY[0]` indexes into it. **Append new
  campaigns to the end** — Lipoma Removal was added as index 6 on 23 Sep for
  exactly this reason.
- `LIVE` is a `Set` of campaign indexes still ACTIVE at Meta, not a single index.
  It became a set on 23 Sep when Lipoma started and WhatsApp was paused. Keep it
  in step with the statuses or the "live" tag lies.
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer)
  and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
