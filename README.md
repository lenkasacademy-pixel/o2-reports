# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).
The month is **closed and fully settled** - there is no live part-day left in it.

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

Frozen **29 Nov 2026, 8:15 am IST**. **September is closed and fully settled**,
so the window is the whole month of delivery, **4-30 Sep**, and there is no
part-day in the data at all.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

`SNAP_DAY` is now the empty string: nothing is excluded, because nothing is
unsettled. The Yesterday card re-labels itself "Last day of the month" and reads
30 Sep. When this report is next pointed at a live month, set `SNAP_DAY` back to
the part-day and the card reverts on its own (`CLOSED` in `render()`).

**The two closing days bought volume, not conversations.** 29-30 Sep added
38 calls on Rs 2,100.72 - but only **5** of them held twenty seconds and only
**1** held sixty. That is the whole story of this refresh:

| window | spend | calls | per call | 20s+ | per 20s call |
|---|---|---|---|---|---|
| 4-28 Sep (as published) | Rs 28,994.36 | 399 | Rs 51.08 | 100 | Rs 203.83 |
| 4-28 Sep (re-pulled) | Rs 28,998.89 | 399 | Rs 51.10 | 100 | Rs 203.87 |
| 4-29 Sep | Rs 30,055.09 | 419 | Rs 51.18 | 103 | Rs 208.19 |
| **4-30 Sep (final)** | **Rs 31,099.61** | **437** | **Rs 51.46** | **105** | **Rs 214.17** |

Cost per call placed barely moved (Rs 51.08 -> Rs 51.46, still inside the
Rs 49-53 band every refresh has sat in - read it as flat). Cost per
twenty-second call rose 5%, from Rs 203.83 to **Rs 214.17**, and all of that
came from those last two days.

**29 September is the part-day lesson, in one line.** When this report was
frozen on 29 Sep the 29th read **Rs 71.22 for 3 calls**. Settled, it is
**Rs 1,056.20 for 20 calls** - fifteen times the spend. Never let a part-day
near a headline.

**Meta revised 4-28 Sep up by Rs 4.53** between the 29 Sep pull and this one,
with no call counts moving.

**Only Pain Management is still ACTIVE.** Lipoma Removal is now PAUSED, so
`LIVE` is down to the single index 4. Every other campaign on the account is
paused.

| campaign | spend | calls | per call | 20s+ | per 20s | 60s+ | per 60s |
|---|---|---|---|---|---|---|---|
| Pain Management | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 | 32 | Rs 403.14 |
| Lipoma Removal | Rs 3,493.24 | 102 | **Rs 34.25** | 21 | Rs 166.34 | 6 | Rs 582.21 |
| Endoscopy | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 | 4 | Rs 865.24 |
| Autism | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 | 4 | Rs 532.78 |
| Kukatpally (1 day) | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 | 1 | Rs 502.22 |

**Lipoma closes as the cheapest line per call placed, by a wide margin** -
Rs 34.25 against Rs 56.70 for everything else, and it held that lead on every
one of its nine days. It is also the best 20-second rate on the account
(Rs 166.34). Its weakness is depth: only 6 of 102 calls (5.9%) reached sixty
seconds, against Pain Management's 32 of 222 (14.4%).

**Pain Management is the dearest line but the one that holds callers.** 29.4% of
its 222 calls passed twenty seconds and 14.4% passed sixty - roughly double
Lipoma's depth - which is why it is still the only campaign running.

**Keep both headline rows in front of the client**, because Lipoma is holding
the average down on its own:

| | 4-28 Sep | **4-30 Sep (final)** |
|---|---|---|
| Cost per call placed | Rs 51.08 | **Rs 51.46** |
| ...excluding Lipoma | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 203.83 | **Rs 214.17** |
| ...excluding Lipoma | Rs 213.69 | **Rs 226.13** |

Per-call figures cover **call campaigns only** (Rs 22,488.01 of the
Rs 31,099.61): NRI Elder Care drives website traffic and the NRI + Bengaluru
campaign optimised for WhatsApp conversations, so both sit outside every
per-call figure.

**18 September was a near-total stop** - the whole account spent Rs 6.43 that
day, 122 impressions. Kept here because nobody has explained it yet; delivery
was normal from the 19th to the end of the month.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44
each - unchanged, as it has been since 23 Sep. On this pull Meta reported
29 total messaging connections, 27 first replies, 13 conversations past one
message and 5 past three; the "past five messages" key was **not returned this
time** (it read 3 on the 29 Sep pull), so treat that one as unavailable rather
than zero. Bengaluru buys a conversation for Rs 160.80 against Gulf's Rs 273.88
(ad-set level, unchanged since the campaign stopped). None of this is on the
page: the `DAILY` row format has no field for messaging depth.

**NRI Elder Care** closes at Rs 2,686.81 across four days. Its `HEnquiry`
result still reports "Not available", so it has no countable outcome on the
page - only spend.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a
part-day**, and `YDAY` the last complete day, which is what the Yesterday card
reads. Both are plain constants — move them together on every refresh, or the
card will silently show a stale day.

Now that September has closed, `SNAP_DAY` is `""`. `render()` derives
`CLOSED = !SNAP_DAY || !R.some(r=>r[1]===SNAP_DAY)`; when it is true nothing is
excluded from the headline totals, the card titles itself "Last day of the
month", and the "still counting" line is replaced. Point this report at a live
month again and the only change needed is to set `SNAP_DAY` back to the
part-day — the card and the totals revert on their own.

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
