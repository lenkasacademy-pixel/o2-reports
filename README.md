# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).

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

Frozen **18 Dec 2026, 8:06 am IST**, covering **4-30 Sep** - the whole of
September, and **every day in it is settled**. There is no part-day in this
report any more, so `SNAP_DAY` is empty and nothing is excluded from the
headlines. `YDAY` is 30 Sep, the last day in the data.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**September closed with two ordinary days and then the month ran out.** The
29th took Rs 1,056.20 for 20 calls (Rs 52.81) and the 30th Rs 1,044.52 for 18
calls (Rs 58.03) - Pain Management and Lipoma only, the same two lines that were
left standing on the 28th.

| | 29 Sep | 30 Sep |
|---|---|---|
| Pain Management | Rs 669.68 - 9 calls - Rs 74.41 | Rs 587.29 - 5 calls - Rs 117.46 |
| Lipoma | Rs 386.52 - 11 calls - Rs 35.14 | Rs 457.23 - 13 calls - Rs 35.17 |

**The 29th was previously published as a part-day and has settled hard.** It read
Rs 71.22 for 3 calls at the 29 Sep 11:10 am snapshot; settled it is Rs 1,056.20
for 20 calls. That is the part-day guard doing its job - had the 29th been let
into the headline it would have shown a near-dead day.

**Meta also revised 28 September after publication**, by Rs 4.53 in total
(Autism +Rs 0.74, Pain +Rs 0.77, Lipoma +Rs 3.02) with no call counts moving.
Impressions moved with it (+91). Minor, but it is why the 28th no longer reads
Rs 1,558.97.

**Cost per 20-second call rose on the last two days** - Rs 203.83 to Rs 214.17.
The two days bought 38 placed calls but only 5 that held twenty seconds, so the
20-second rate took the whole Rs 2,105.25 of extra call spend against very little
extra duration. Cost per call placed barely moved: Rs 51.08 to Rs 51.46.

| | 4-22 | 4-23 | 4-24 | 4-26 | 4-27 | 4-28 | 4-30 |
|---|---|---|---|---|---|---|---|
| Cost per call placed | Rs 50.37 | Rs 51.03 | Rs 49.39 | Rs 52.12 | Rs 51.28 | Rs 51.08 | **Rs 51.46** |
| ...excluding Lipoma | Rs 51.55 | Rs 53.24 | Rs 52.64 | Rs 56.01 | Rs 55.52 | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 186.55 | Rs 184.36 | Rs 181.34 | Rs 209.78 | Rs 204.56 | Rs 203.83 | **Rs 214.17** |
| ...excluding Lipoma | Rs 187.72 | Rs 191.08 | Rs 194.87 | Rs 226.53 | Rs 217.69 | Rs 213.69 | **Rs 226.13** |

Across every refresh recorded here the per-call rate has stayed inside Rs 49-53;
read it as flat. Lipoma is still holding the average down on its own - it closes
September at **Rs 3,493.24 for 102 calls, Rs 34.25 each**, against Rs 56.70 for
everything else. Keep both rows in front of the client. Per-call figures cover
**call campaigns only**: NRI Elder Care drives website traffic and the NRI +
Bengaluru campaign optimised for WhatsApp conversations, so both sit outside
every per-call figure.

Final per-campaign close for September:

| Campaign | Spend | Placed | Each | 20s | Each | 60s | Each |
|---|---|---|---|---|---|---|---|
| Pain Management | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 | 32 | Rs 403.14 |
| Lipoma Removal | Rs 3,493.24 | 102 | Rs 34.25 | 21 | Rs 166.34 | 6 | Rs 582.21 |
| Endoscopy 6 km | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 | 4 | Rs 865.24 |
| Autism | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 | 4 | Rs 532.78 |
| Kukatpally v2 | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 | 1 | Rs 502.22 |

**Only Pain Management still reads ACTIVE.** Lipoma went PAUSED after October, so
`LIVE` is now the single index `{4}`. Autism, Endoscopy, Kukatpally, WhatsApp and
NRI Elder Care are all paused or archived.

> ## The account kept running in October, and this report does not cover it
>
> **Scope is September only, so October is deliberately absent - but it is real
> delivery the client paid for.** October 2026 took **Rs 18,476.76** on two
> campaigns:
>
> | October | Spend | Calls | Each |
> |---|---|---|---|
> | Pain Management | Rs 14,020.41 | 162 | Rs 86.55 |
> | Lipoma Removal | Rs 4,456.35 | 111 | Rs 40.15 |
>
> Pain Management's October calls cost **Rs 86.55** against Rs 58.11 in September
> - a 49% rise - while Lipoma held at Rs 40.15. **The account has spent nothing
> since 31 October**: November and December are Rs 0.00 to date, with Pain
> Management still reading ACTIVE. Either the report should grow an October tab
> (the way `halcyon-reports` does months) or someone should say why the account
> stopped. This is a scope decision, not a data problem, so nothing here was
> changed for it.

**18 September was a near-total stop** - the whole account spent Rs 6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44 each
- unchanged from the previous cut. Meta also reports how far each went: 27 first
replies, 13 conversations past one message, 5 past three. None of that is on the
page; the `DAILY` row format has no field for messaging depth.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the still-running part-day, if the data has one, and `YDAY` the last
complete day, which is what the Yesterday card reads. Both are plain constants -
move them together on every refresh, or the card will silently show a stale day.
**When the window has no live part-day, set `SNAP_DAY` to `""`** - every day then
counts toward the headlines and the Yesterday card says the month is complete
instead of naming a day that is still counting. That is the state now that
September has closed.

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
