# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4–30 Sep; 4 Sep was the first day with delivery).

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

Frozen **31 Dec 2026, 8:00 am IST**, data window **4–30 September** — the whole month.
September closed three months ago and **every day in it is now settled**, so there is no
part-day to hold back: `SNAP_DAY` is `null` and the full month sets the headline.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The part-day rule earned its keep.** The previous cut published 29 Sep as a part-day
worth ₹71.22 and 3 calls, and kept it out of every total. The day settled at
**₹1,056.20 and 20 calls** — fifteen times the spend. Had it been allowed into the
headline it would have read as a near-dead day. 30 Sep then closed the month at
₹1,044.52 and 18 calls.

**The account stopped after September.** Only Pain Management and Lipoma ran the last
two days; Lipoma is now PAUSED at Meta and **Pain Management is the only campaign still
ACTIVE** (`LIVE` is down to one index). The account spent nothing in November or
December.

| Last two days | spend | calls | each | 20s |
|---|---|---|---|---|
| 29 Sep — Pain Management | ₹669.68 | 9 | ₹74.41 | 1 |
| 29 Sep — Lipoma | ₹386.52 | 11 | ₹35.14 | 2 |
| 30 Sep — Pain Management | ₹587.29 | 5 | ₹117.46 | 0 |
| 30 Sep — Lipoma | ₹457.23 | 13 | ₹35.17 | 2 |

**Final per-campaign figures for the month** (call campaigns, ex-GST):

| Campaign | spend | calls | per call | 20s | per 20s call |
|---|---|---|---|---|---|
| Pain Management · Sep 2026 | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 |
| Lipoma Removal · Calls | ₹3,493.24 | 102 | **₹34.25** | 21 | ₹166.34 |
| Endoscopy · 6 km radius | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 |
| Kukatpally Calls · Clean v2 | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 |

**Lipoma finished the cheapest line per call placed by a wide margin** — ₹34.25 against
₹56.70 for every other call campaign put together. Pain Management, which took 57% of
the call budget, closed at ₹58.11.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each — unchanged
from the previous cut, as is the depth breakdown (27 first replies, 13 conversations past
one message, 5 past three, 3 past five, every deep one in the Gulf ad set). None of that is
on the page: the `DAILY` row format has no field for messaging depth.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions. Still unexplained; delivery was normal either side of it.

**Out of scope: October.** The account went on to spend **₹18,476.76 across October 2026**
(283,130 impressions) before stopping. This report is September-only by design, so none of
that appears here. If the client wants it, October needs its own treatment — a decision for
a human, not a silent widening of the scope.

**Read the headline carefully — Lipoma is still holding the average down:**

| | 4–22 | 4–23 | 4–24 | 4–26 | 4–27 | 4–28 | **4–30 (final)** |
|---|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹51.03 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹53.24 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹184.36 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹191.08 | ₹194.87 | ₹226.53 | ₹217.69 | ₹213.69 | **₹226.13** |

The per-call rate stayed inside ₹49–₹53 across every refresh and closed at ₹51.46 — read it
as flat. The 20-second rate is the one that drifted: the last two days added ₹2,101 of call
spend for only 5 more calls that held twenty seconds, which is what took it from ₹203.83 to
₹214.17. Keep both rows in front of the client. Per-call figures cover **call campaigns
only**: NRI Elder Care drives website traffic and the NRI + Bengaluru campaign optimised
for WhatsApp conversations, so both sit outside every per-call figure.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` names a part-day to keep out of every total, and `YDAY` is the last
complete day, which is what the Yesterday card reads. Both are plain constants —
move them together on every refresh, or the card will silently show a stale day.
With September fully settled `SNAP_DAY` is `null`, which keeps every day in the
totals; the Yesterday card says so instead of naming a day that is still counting.
**Set it again the moment this report is extended to cover a live day.**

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
