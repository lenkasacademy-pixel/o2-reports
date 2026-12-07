# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (from 4 Sep, the first day with delivery; the month is now complete and settled).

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

Frozen **7 Dec 2026, 8:25 am IST**, covering **4-30 Sep — the whole month, now
closed**. There is no part-day in the data any more, so `SNAP_DAY` is `""` and every
day on the page counts towards the totals.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds** (₹478.47 for a minute).

**The part-day guard earned its keep.** The 29th was published as a part-day at
₹71.22 for 3 calls. It settled at **₹1,056.20 for 20 calls** — fifteen times the
spend. Had it been allowed into the September headline it would have dragged the
month's cost per call down by about a rupee on figures that were a few hours old.
Meta also revised **28 Sep up by ₹4.53** after publication (₹1,558.97 → ₹1,563.50:
Autism +₹0.74, Pain +₹0.77, Lipoma +₹3.02); no call counts moved. Nothing from
4-27 Sep moved at all — those days reconcile to the paisa against the account total.

**The month closed on two campaigns and ended on one.** 29 and 30 Sep were Pain
Management and Lipoma only; Autism last spent on the 28th, Endoscopy on the 27th.
Lipoma Removal is now **PAUSED** (last spend 30 Sep), so `LIVE` is down to
`{4}` — Pain Management alone.

| Campaign | spend | calls | each | 20s | each |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | ₹166.34 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 |
| Kukatpally (one day) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 |

**Lipoma held its lead to the end.** ₹34.25 a call across 102 calls against
₹56.70 for every other call campaign put together, and the cheapest 20-second call
on the account bar none. Its daily rate did drift up over its nine days
(₹31.79 a call on 22-23 Sep, ₹34.97 over 24-30), so the gap is narrowing, not
widening. Pain Management, the only campaign still running, is the dearest of the four
real campaigns at ₹58.11 — but it holds callers best, 61 of its 222 calls (27%)
past twenty seconds.

**Read the headline carefully — Lipoma is still holding the average down:**

| | 4-22 | 4-23 | 4-24 | 4-26 | 4-27 | 4-28 | **4-30 final** |
|---|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹51.03 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹53.24 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹184.36 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |

Across every cut recorded here the per-call rate has stayed inside ₹49-₹53; read it
as flat. Per-call figures cover **call campaigns only**: NRI Elder Care drives
website traffic and the NRI + Bengaluru campaign optimised for WhatsApp
conversations, so both sit outside every per-call figure.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it; delivery was normal on either side of it and stayed normal to the
end of the month.

**WhatsApp closes at ₹5,924.79 for 27 conversations, ₹219.44 each** (re-pulled with
this refresh; unchanged, the campaign has not spent since 22 Sep). Depth as Meta
reports it today: 29 total messaging connections, 27 first replies, 13
conversations past one message, 5 past three. The `messaging_user_depth_5` key is
**no longer returned at all**, so the "3 past five" figure quoted in earlier cuts
cannot be reproduced — do not carry it forward. None of this is on the page; the
`DAILY` row format has no field for messaging depth.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still counting**,
and `YDAY` the last day the report covers, which is what the Yesterday card reads.
Both are plain constants — move them together on every refresh, or the card will
silently show a stale day. **Once the month has closed, set `SNAP_DAY` to `""`**: no
row matches it, nothing is excluded, and the card relabels itself "Last day of the
month". Never leave a real date in `SNAP_DAY` after that day has settled — it would
quietly drop a full settled day out of every headline.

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
