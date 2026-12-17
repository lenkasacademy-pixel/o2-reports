# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4–30 Sep; 4 Sep was the first day with delivery).
The month is complete — see the October note below for what is deliberately excluded.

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

Frozen **17 Dec 2026, 8:00 am IST**, covering **4–30 Sep — September 2026 is now
complete and fully settled**, so there is no part-day anywhere in the window and
every day in the file sets the headline.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**This refresh closed the month.** The previous cut stopped at the 28th with the
29th as a part-day; both remaining days are now settled and the 28th itself moved.

| | published 29 Sep | now |
|---|---|---|
| Window | 4–28 Sep (29th part-day) | 4–30 Sep (complete) |
| Ad spend | ₹28,994.36 | ₹31,099.61 |
| Calls placed | 399 | 437 |
| Cost per call placed | ₹51.08 | **₹51.46** |
| Cost per 20-second call | ₹203.83 | **₹214.17** |

**The 29th is the clearest part-day lesson this report has recorded.** When it was
published as a part-day it read ₹71.22 for 3 calls. Settled, it is **₹1,056.20 for
20 calls** — fifteen times the spend. Nothing was wrong with either number; the day
simply had not happened yet. This is exactly what `SNAP_DAY` exists to keep out of a
headline.

**28 September settled up by ₹4.53** (Autism +₹0.74, Pain +₹0.77, Lipoma +₹3.02),
with no call counts moved. It closes at ₹1,563.50 for 32 calls, ₹48.86 each.

**The last two days of the month, by campaign:**

| | spend | calls | each | 20s |
|---|---|---|---|---|
| **29 Sep** — Pain Management | ₹669.68 | 9 | ₹74.41 | 1 |
| **29 Sep** — Lipoma | ₹386.52 | 11 | ₹35.14 | 2 |
| **30 Sep** — Pain Management | ₹587.29 | 5 | ₹117.46 | 0 |
| **30 Sep** — Lipoma | ₹457.23 | 13 | ₹35.17 | 2 |

**Pain Management ended the month badly and Lipoma ended it well.** Pain's last
three days read ₹63.18 → ₹74.41 → ₹117.46 a call on shrinking volume (11 → 9 → 5),
and it closes the month at ₹58.11 across 222 calls. Lipoma did the opposite —
₹41.45 → ₹35.14 → ₹35.17 — and **closes as by far the cheapest line on the
account at ₹34.25 a call across 102 calls**, against ₹55.07 for every other call
campaign put together. Excluding Lipoma the account sits at ₹56.70 a call.

**Both headline rates rose on the final two days**, because those days were dearer
than the month's average and the 29th's real figures replaced a part-day that had
barely spent:

| | 4–22 | 4–24 | 4–27 | 4–28 | 4–29 | 4–30 |
|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹49.39 | ₹51.28 | ₹51.10 | ₹51.18 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹52.64 | ₹55.52 | ₹55.26 | ₹55.78 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹181.34 | ₹204.56 | ₹203.87 | ₹208.19 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹194.87 | ₹217.69 | ₹213.71 | ₹219.14 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49–₹53 —
read it as flat for the whole month. Per-call figures cover **call campaigns only**:
NRI Elder Care drives website traffic and the NRI + Bengaluru campaign optimised
for WhatsApp conversations, so both sit outside every per-call figure.

**Final campaign standings (whole month, call campaigns):**

| campaign | spend | calls | per call | 20s+ | per 20s call |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | ₹166.34 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 |
| Kukatpally (one-day test) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 |

**Only Pain Management is still ACTIVE at Meta; `LIVE` is now `{4}`.** Lipoma is
PAUSED. Autism and Endoscopy were already paused at the previous cut.

**`SNAP_DAY` is now the empty string.** September is over, so no day in the window
is still accruing and nothing should be held out of the totals. The Yesterday card
reads `YDAY` = 30 Sep and now says "The month is complete and fully settled" in
place of the part-day warning. If this report is ever extended to a live month,
set `SNAP_DAY` back to that month's running day.

## October 2026 is real delivery and is NOT on this page

The account kept running into October: **₹18,476.76 of ad spend, 283,130
impressions, 273 calls** — Pain Management ₹14,020.41 (162 calls) and Lipoma
₹4,456.35 (111 calls). Nothing has spent since October; November and December are
both ₹0.00.

That is 37% again on top of the whole of September, and **this report deliberately
does not show it**, because the scope recorded at the top of this file is September
2026 only and the page has no month tab bar. Adding October means either widening
the scope or giving this report the month-tab structure `halcyon-reports` uses.
**That is a decision for a human, not for a refresh** — flagged rather than done.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each —
unchanged, because the campaign has spent nothing since September. Meta also
reports how far each went: 27 first replies, 13 conversations past one message, 5
past three, 3 past five — and every one of the deep ones is the Gulf ad set.
Bengaluru buys a conversation for ₹160.80 against Gulf's ₹273.88. None of that is
on the page yet; the `DAILY` row format has no field for messaging depth.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery has been normal since.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a part-day**,
and `YDAY` the last complete day, which is what the Yesterday card reads. Both are
plain constants — move them together on every refresh, or the card will silently
show a stale day. When the window contains no running day at all, `SNAP_DAY` is the
empty string: the page then counts every day and drops the part-day warning.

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
