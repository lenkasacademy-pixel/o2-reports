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

Frozen **12 Dec 2026, 8:05 am IST**, covering **4-30 Sep** — the whole month,
complete and long settled. There is no part-day in this cut any more, so
`SNAP_DAY` is `null` and every day counts towards the headline.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**The month is closed and the account went quiet.** The last September cut was
taken on the 29th while that day was still filling (it was published as a
Rs 71.22 part-day, 3 calls). It settled at **Rs 1,056.20 for 20 calls** and the
30th added **Rs 1,044.52 for 18 calls**, so the two days Meta had not finished
counting are worth Rs 2,100.72 and 38 calls. Both headline rates edged up as a
result: cost per call Rs 51.08 -> **Rs 51.46**, the 20-second call
Rs 203.83 -> **Rs 214.17**. Meta also revised 28 Sep up by Rs 4.53 (Lipoma
+Rs 3.02, Pain +Rs 0.77, Autism +Rs 0.74); no call counts moved.

| | 29 Sep | 30 Sep |
|---|---|---|
| Pain Management | Rs 669.68 · 9 calls · Rs 74.41 | Rs 587.29 · 5 calls · Rs 117.46 |
| Lipoma | Rs 386.52 · 11 calls · Rs 35.14 | Rs 457.23 · 13 calls · Rs 35.17 |
| Day | Rs 1,056.20 · 20 calls · Rs 52.81 | Rs 1,044.52 · 18 calls · Rs 58.03 |

**Only Pain Management is still ACTIVE at Meta** — Lipoma is now PAUSED, so
`LIVE` is down to `{4}`. Pain Management closes September at Rs 12,900.47 for
222 calls (**Rs 58.11** each), 61 of them over twenty seconds at Rs 211.48 and
32 over a minute at Rs 403.14. It remains the dearest line per call placed and
the best line on calls that last.

**Lipoma is still the cheapest line per call placed, and it finished that way** —
Rs 3,493.24 for **102 calls at Rs 34.25**, against Rs 56.70 for every other call
campaign. Its 30 Sep rate (Rs 35.17) is level with its 29th (Rs 35.14): no drift
at the end.

**Autism, Endoscopy and Kukatpally all closed where they stood.** Autism
Rs 2,131.13 / 42 calls / Rs 50.74; Endoscopy Rs 3,460.95 / 66 / Rs 52.44 with
only 12 past twenty seconds (**Rs 288.41 per real conversation**); the one-day
Kukatpally test Rs 502.22 / 5 / Rs 100.44.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44
each — unchanged. On depth Meta now reports 27 first replies, 13 conversations
past one message and 5 past three, and **no longer returns a depth-5 figure at
all** (the 29 Sep cut recorded 3 past five). Treat the earlier "3 past five" as
superseded rather than as a drop in quality: the key is absent, not zero-valued.
Bengaluru vs Gulf splits were not re-pulled this refresh. None of this is on the
page; the `DAILY` row format has no field for messaging depth.

**Read the headline carefully — Lipoma is still holding the average down:**

| | 4-22 | 4-23 | 4-24 | 4-26 | 4-27 | 4-28 | 4-30 |
|---|---|---|---|---|---|---|---|
| Cost per call placed | Rs 50.37 | Rs 51.03 | Rs 49.39 | Rs 52.12 | Rs 51.28 | Rs 51.08 | **Rs 51.46** |
| …excluding Lipoma | Rs 51.55 | Rs 53.24 | Rs 52.64 | Rs 56.01 | Rs 55.52 | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 186.55 | Rs 184.36 | Rs 181.34 | Rs 209.78 | Rs 204.56 | Rs 203.83 | **Rs 214.17** |
| …excluding Lipoma | Rs 187.72 | Rs 191.08 | Rs 194.87 | Rs 226.53 | Rs 217.69 | Rs 213.69 | **Rs 226.13** |

Across every refresh recorded here the per-call rate has stayed inside
Rs 49-Rs 53; read it as flat. The 20-second rate is the one that moved, and it
moved because the last two days of the month bought 38 calls but only 5 that
held. Keep both rows in front of the client. Per-call figures cover **call
campaigns only**: NRI Elder Care drives website traffic and the NRI + Bengaluru
campaign optimised for WhatsApp conversations, so both sit outside every
per-call figure.

**18 September was a near-total stop** — the whole account spent Rs 6.43 that
day, 122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal for the rest of the month.

## Out of scope: October

The account kept running into October and then stopped for good. **1-24 Oct took
Rs 18,476.76 across 21 days and nothing has been spent since 24 Oct** (verified
to 12 Dec 2026). That is deliberately **not** in `index.html`: the scope of this
report is September 2026. If the client wants October, it needs a month tab the
way `halcyon-reports` does it — one `DAILY_*` array, one `MONTHS` entry, one
tab button — not an extension of the September arrays.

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
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer,
  and the baked-figures comment above `CAMPS`) and here.
- `SNAP_DAY` is `null` whenever the month being shown is closed and every day in
  it is settled. The part-day guard, the "so far" tag and the card sub-line all
  key off it, so setting it to a date that is not in `DAILY` is wrong — use
  `null` instead, and keep `YDAY` on the last day that actually delivered.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
