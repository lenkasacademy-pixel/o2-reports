# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (from 4 Sep, the first day with delivery).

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

Frozen **2 Dec 2026, 8:11 am IST**, covering the whole of **4-30 September** -- the
month is closed and every day in it is settled, so nothing is excluded any more.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**September is now a closed month, not a running one.** The previous cut stopped at
the 28th and treated the 29th as a live part-day. Both of those days have long since
settled, and the 30th has been added:

| | published (4-28 + part 29) | now (4-30, settled) |
|---|---|---|
| Ad spend | Rs 28,994.36 | **Rs 31,099.61** |
| Calls placed | 399 | **437** |
| Cost per call placed | Rs 51.08 | **Rs 51.46** |
| 20-second calls | 100 | **105** |
| Cost per 20s call | Rs 203.83 | **Rs 214.17** |
| 60-second calls | 46 | **47** |

**What the two added days were.** 29 Sep was a part-day at Rs 71.22 when it was
published; it settled at **Rs 1,056.20 for 20 calls**. 30 Sep is new: **Rs 1,044.52
for 18 calls**. Both days are Pain Management and Lipoma only. Meta also revised
28 Sep up by Rs 4.53 (Autism +0.74, Pain +0.77, Lipoma +3.02); no call counts moved.

**Both headline rates went up, and the part-day is why.** The 29th had been
published at Rs 71.22 for 3 calls -- a flattering fragment. Settled, those two days
cost Rs 2,100.72 for 38 calls (Rs 55.28 each), above the month's Rs 51.46, so the
averages rose. This is the part-day guard working as intended in reverse: the
published numbers were never wrong, they were just incomplete.

**Lipoma is still the cheapest line.** Over the full month it took Rs 3,493.24 for
**102 calls at Rs 34.25**, against Rs 56.70 for every other call campaign. Pain
Management closes at Rs 12,900.47 for 222 calls (Rs 58.11) and keeps the best
duration share: 61 of 222 (27%) held twenty seconds.

**Only Pain Management is ACTIVE at Meta now**; Lipoma, Autism, Endoscopy,
Kukatpally, NRI Elder Care and WhatsApp all read PAUSED. `LIVE` is `{4}`.

### October 2026 is out of scope and not on the page

The account spent **Rs 18,476.76 in October** -- Pain Management Rs 14,020.41
(162 calls) and Lipoma Rs 4,456.35 (111 calls) -- and nothing at all in November or
December. This report's scope is September only, so October is deliberately absent.
**That is a decision for a human, not a data gap:** a client opening this page in
December sees a September report while a month of real delivery goes unreported.
Adding it is cheap -- October needs one more `DAILY` block and no new campaigns, both
of its spenders are already in `CAMPS` -- but it widens what the client is shown, so
it is not done here.

### The part-day guard when there is no part-day

`SNAP_DAY` is now the empty string. The page filters `DAILY` on
`r[1]!==SNAP_DAY`, so an empty value excludes nothing and all 26 delivery days
count toward the headlines -- which is right, because a two-month-old month has no
unsettled day to protect against. The caveat line under the day card is now
conditional on `SNAP_DAY` actually appearing in `DAILY`; when it does not, it reads
that September is closed and settled.

`YDAY` is `2026-09-30` and the card that reads it has been **relabelled from
"Yesterday" to "Final day"**. "Yesterday - 30 Sep" on a page stamped 2 December was
simply false. If this report ever goes back to tracking a live month, set `SNAP_DAY`
to the part-day again and the old wording is the honest one -- change it back.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data (a part-day) and `YDAY` the last
complete day, which is what the Yesterday card reads. Both are plain constants —
move them together on every refresh, or the card will silently show a stale day.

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
