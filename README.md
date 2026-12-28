# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep is the first day with delivery).
The month is closed - the account has kept running since, but this report does not.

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

Frozen **28 Dec 2026, 8:00 am IST**, covering **4-30 Sep** - September is now a
**closed month**, so there is no part-day left in scope and every day on the page is
final. (`SNAP_DAY` is therefore empty; see "GST and dates" below.)
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**The month closed with two more days than the last cut, and almost nothing moved.**
The previously published cut stopped at 28 Sep because the 29th was then a part-day.
The 29th settled at Rs 1,056.20 for 20 calls (Rs 52.81 each) and the 30th at
Rs 1,044.52 for 18 calls (Rs 58.03) - both ordinary days. Adding them took the month
from 399 calls to 437 and nudged cost per call from Rs 51.08 to **Rs 51.46**.

**Meta's revision of the already-published window was three paise.** Re-pulled over
the same 4-28 Sep range the account now reads Rs 51.10 per call and Rs 203.87 per
20-second call, against the Rs 51.08 / Rs 203.83 published on 29 Sep. Call counts did
not move at all. Three months on, September is settled.

**Only Pain Management is still ACTIVE.** Lipoma Removal has since been paused, so
`LIVE` is down to a single campaign index. Autism, Endoscopy, Kukatpally and both
non-call campaigns are paused or archived.

| campaign | spend | calls | each | 20s | each | 60s | each |
|---|---|---|---|---|---|---|---|
| Pain Management | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 | 32 | Rs 403.14 |
| Lipoma Removal | Rs 3,493.24 | 102 | **Rs 34.25** | 21 | Rs 166.34 | 6 | Rs 582.21 |
| Endoscopy | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 | 4 | Rs 865.24 |
| Autism | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 | 4 | Rs 532.78 |
| Kukatpally (one-day test) | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 | 1 | Rs 502.22 |

**Lipoma stayed the cheapest line to the end** - Rs 34.25 a call across the whole
month, and the cheapest 20-second call too (Rs 166.34). Excluding it the account sits
at **Rs 56.70 a call** and Rs 226.13 per 20-second call. Keep both rows in front of
the client: one campaign is holding the average down.

Per-call figures cover **call campaigns only** (Rs 22,488.01 of the Rs 31,099.61).
NRI Elder Care drives website traffic (Rs 2,686.81) and the NRI + Bengaluru campaign
optimised for WhatsApp conversations (Rs 5,924.79), so both sit outside every
per-call figure.

**18 September was still a near-total stop** - Rs 6.43 for the day, 122 impressions.
Three months later Meta has never revised it. Nobody has explained it.

**WhatsApp closes at** Rs 5,924.79 for **27 conversations**, Rs 219.44 each: 27 first
replies, 29 total messaging connections, 13 conversations past one message and 5 past
three. Unchanged from the last cut. None of it is on the page - `DAILY`'s `placed`
is phone calls only, and the page renders msg rows as "no calls - WhatsApp".

**The account did not stop at the end of September.** It has kept spending through
October, November and December 2026. This report is deliberately scoped to September
only (see below); extending it is a client decision, not a refresh step.

| | 4-22 | 4-23 | 4-24 | 4-26 | 4-27 | 4-28 | **4-30 (final)** |
|---|---|---|---|---|---|---|---|
| Cost per call placed | Rs 50.37 | Rs 51.03 | Rs 49.39 | Rs 52.12 | Rs 51.28 | Rs 51.08 | **Rs 51.46** |
| ...excluding Lipoma | Rs 51.55 | Rs 53.24 | Rs 52.64 | Rs 56.01 | Rs 55.52 | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 186.55 | Rs 184.36 | Rs 181.34 | Rs 209.78 | Rs 204.56 | Rs 203.83 | **Rs 214.17** |
| ...excluding Lipoma | Rs 187.72 | Rs 191.08 | Rs 194.87 | Rs 226.53 | Rs 217.69 | Rs 213.69 | **Rs 226.13** |

Across every cut recorded here the per-call rate stayed inside Rs 49-Rs 53; read it as
flat. The 20-second rate drifted up over the month and finished at Rs 214.17.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a part-day**,
and `YDAY` the last complete day, which is what the Yesterday card reads. Both are
plain constants - move them together on every refresh, or the card will silently show
a stale day. **Now that September is closed, `SNAP_DAY` is `""`**: no day in scope is
unsettled, so nothing is excluded from the headline totals and no row is tagged "so
far". The Yesterday card says so in place of the "still counting" line. If this report
is ever extended to a live month, set `SNAP_DAY` back to that month's part-day.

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
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer,
  and the comment above the baked figures - four places) and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
