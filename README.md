# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).
The month is complete - see "October 2026 is outside this report's scope" below.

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

Frozen **24 Dec 2026, 8:05 am IST**. **September 2026 is closed** and every day
on the page is settled, so there is no part-day held out of the totals any more
(`SNAP_DAY` is `null`; see below). Window **4-30 Sep**.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**This refresh closed the month.** The previous cut was frozen on 29 Sep at
11:10 am and stopped at the 28th, with the 29th showing as a Rs 71.22 part-day.
Those two missing days were ordinary ones: 29 Sep settled at Rs 1,056.20 for 20
calls (Rs 52.81) and 30 Sep at Rs 1,044.52 for 18 calls (Rs 58.03). Meta also
revised 28 Sep up by Rs 4.53 after publication (Pain +Rs 0.77, Lipoma +Rs 3.02,
Autism +Rs 0.74); no call counts moved on that day.

Adding the two days lifted both headline rates: cost per call Rs 51.08 ->
**Rs 51.46**, the 20-second call Rs 203.83 -> **Rs 214.17**. Both are still
inside the Rs 49-53 band every cut of this report has sat in; read the per-call
rate as flat across the month.

| Campaign | days | spend | calls | per call | 20s | per 20s |
|---|---|---|---|---|---|---|
| Pain Management | 21 | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 |
| Lipoma Removal | 9 | Rs 3,493.24 | 102 | **Rs 34.25** | 21 | **Rs 166.34** |
| Endoscopy | 5 | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 |
| Autism | 6 | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 |
| Kukatpally (one-day test) | 1 | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 |
| NRI Elder Care (website) | 4 | Rs 2,686.81 | - | - | - | - |
| NRI + Bengaluru (WhatsApp) | 11 | Rs 5,924.79 | - | - | - | - |

**Lipoma finished the cheapest line on the account and the only one to run to
the end of the month.** It took Rs 3,493.24 for 102 calls at Rs 34.25, against
Rs 56.70 for every other call campaign put together, and its 20-second call cost
Rs 166.34 against Rs 226.13 for the rest. Keep both rows in front of the client:
the account rate flatters itself on Lipoma's back.

| | 4-22 | 4-24 | 4-26 | 4-28 | **4-30 (final)** |
|---|---|---|---|---|---|
| Cost per call placed | Rs 50.37 | Rs 49.39 | Rs 52.12 | Rs 51.08 | **Rs 51.46** |
| ...excluding Lipoma | Rs 51.55 | Rs 52.64 | Rs 56.01 | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 186.55 | Rs 181.34 | Rs 209.78 | Rs 203.83 | **Rs 214.17** |
| ...excluding Lipoma | Rs 187.72 | Rs 194.87 | Rs 226.53 | Rs 213.69 | **Rs 226.13** |

**Only Pain Management is still ACTIVE at Meta**, so `LIVE` is now `new Set([4])`.
Lipoma was switched off after 30 Sep and reads PAUSED; Autism (last day 28 Sep),
Endoscopy (27 Sep), Kukatpally, NRI Elder Care and WhatsApp were already paused.

**Reconciliation: clean.** Campaign sums equal the `level: "ad_account"` daily
totals on spend, impressions *and* link clicks on all 26 delivering days, to the
paisa, and each campaign's day rows sum to Meta's own period total on spend,
calls, impressions and clicks. Every 20s/60s/tap division landed on a whole
number.

**18 September was a near-total stop** - the whole account spent Rs 6.43 that
day, 122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal on either side of it.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44
each - unchanged, it last spent on 22 Sep. Meta also reports how far each went:
27 first replies, 13 conversations past one message, 5 past three. Bengaluru
buys a conversation for Rs 160.80 against Gulf's Rs 273.88. None of that is on
the page; the `DAILY` row format has no field for messaging depth.

## October 2026 is outside this report's scope

The account kept spending after September: **Rs 18,476.76 across October 2026**
(283,130 impressions), then nothing at all in November or December. This report
declares itself September-only, and adding a month is not a documented operation
for this page the way it is for `halcyon-reports` - there is no month tab bar
here, and `SNAP_DAY`, `YDAY`, the masthead and the footer all name September.

**So October is deliberately not in this refresh.** If the client wants it, the
page needs either a second report or a month switcher; that is a design decision
for a human, not something to fold in silently under a September headline.

## No part-day while the month is closed

`SNAP_DAY` used to be the live part-day, held out of every total so Meta's ~48h
revisions could not set a headline number. September is over and nothing is
still accruing, so `SNAP_DAY` is now `null`, `LAST_DAY` is `"2026-09-30"` and
`YDAY` points at the 30th. The page drops the "so far" tag and the "still
counting" line accordingly, and the end-of-period card is titled *Last day of
the month* rather than *Yesterday*.

**Put a real date back in `SNAP_DAY` the moment this report covers a running
month again** - the guard is still wired up, it just has nothing to hold out.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the still-accruing part-day, or `null` when the period is closed;
`LAST_DAY` is the last day present in the data and `YDAY` the day the
end-of-period card reads. All three are plain constants — move them together on
every refresh, or the card will silently show a stale day.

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
