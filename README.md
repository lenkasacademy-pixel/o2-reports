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

Frozen **30 Nov 2026, 8:10 am IST**, covering **4–30 Sep — September is now
complete**. Every day on the page is settled, so for the first time there is no
part-day and nothing is held out of the headline (`SNAP_DAY` is empty).
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The account has been dark since 25 Oct 2026.** It ran 1–24 October
(₹18,476.76, outside this report's September scope) and has spent ₹0 on every
day since — 37 consecutive days to 30 Nov. Pain Management still reads ACTIVE at
Meta but has not delivered in over a month. Nothing in September changes because
of that; it is the reason the September numbers are now final.

**What moved since the 29 Sep cut.** The two days that were unsettled then are
now closed, and Meta made one small revision:

| | 4–28 Sep (published 29 Sep) | 4–30 Sep (final) |
|---|---|---|
| Ad spend | ₹28,994.36 | **₹31,099.61** |
| Billed incl. GST | ₹34,213.34 | **₹36,697.54** |
| Calls placed | 399 | **437** |
| Lasted 20s / 60s | 100 / 46 | **105 / 47** |
| Cost per call placed | ₹51.08 | **₹51.46** |
| Cost per 20-second call | ₹203.83 | **₹214.17** |

₹2,100.72 of that is the two new days (29 Sep ₹1,056.20 for 20 calls at ₹52.81;
30 Sep ₹1,044.52 for 18 calls at ₹58.03) and ₹4.53 is Meta settling 28 Sep
upward (Pain +₹0.77, Lipoma +₹3.02, Autism +₹0.74). No call count on 28 Sep moved.

**Lipoma is paused, and it closes as the cheapest line on the account.**
₹3,493.24 for **102 calls at ₹34.25** — against ₹56.70 a call for everything
else. Only Pain Management is still ACTIVE at Meta, so `LIVE` is down to one
campaign.

| campaign | spend | calls | each | 20s | per 20s call | state |
|---|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 | ACTIVE |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | ₹166.34 | PAUSED |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 | PAUSED |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 | PAUSED |
| Kukatpally (one day) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 | PAUSED |

**Read the headline carefully — Lipoma is still holding the average down:**

| | 4–22 | 4–23 | 4–24 | 4–26 | 4–27 | 4–28 | 4–30 |
|---|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹51.03 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹53.24 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹184.36 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹191.08 | ₹194.87 | ₹226.53 | ₹217.69 | ₹213.69 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49–₹53;
read it as flat. The 20-second rate drifted up over the month and finished at
₹214.17, its dearest reading — the last two days booked 38 calls but only 5 that
held twenty seconds. Keep both rows in front of the client. Per-call figures
cover **call campaigns only**: NRI Elder Care drives website traffic and the
NRI + Bengaluru campaign optimised for WhatsApp conversations, so both sit
outside every per-call figure.

**WhatsApp finished paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each
— unchanged from the 29 Sep cut and confirmed by this pull. Meta also reports how
far each went: 27 first replies, 13 conversations past one message, 5 past three,
3 past five — and every one of the deep ones is the Gulf ad set. Bengaluru buys a
conversation for ₹160.80 against Gulf's ₹273.88. None of that is on the page yet;
the `DAILY` row format has no field for messaging depth.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal for the rest of the month.


## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a
part-day**, and `YDAY` the last complete day, which is what the Yesterday card
reads. Both are plain constants — move them together on every refresh, or the
card will silently show a stale day. Now that September is closed there is no
part-day: `SNAP_DAY` is `""`, which keeps every day in the headline totals, and
the card titles itself "Final day" instead of "Yesterday".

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
