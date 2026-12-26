# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (from 4 Sep, the first day with delivery).
The month is now **complete** - 4-30 Sep, every day settled, no part-day.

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

Frozen **26 Dec 2026, 8:00 am IST**, covering **4-30 September - the month is
complete**. Every day is settled, so for the first time nothing is excluded as a
part-day and `SNAP_DAY` is empty.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The 29th is the clearest case yet for excluding the live part-day.** At the
previous snapshot (29 Sep, 11:10 am) the 29th read ₹71.22 for 3 calls. Settled, it
is **₹1,056.20 for 20 calls** - nearly fifteen times the spend. Had that part-day
been allowed into the headline it would have shown the account collapsing on its
last two days. It did not: the 29th and 30th were ordinary days.

| | spend | calls | each | 20s |
|---|---|---|---|---|
| 29 Sep | ₹1,056.20 | 20 | ₹52.81 | 3 |
| 30 Sep | ₹1,044.52 | 18 | ₹58.03 | 2 |

Only **Pain Management** and **Lipoma** ran on those two days; Autism, Endoscopy,
Kukatpally, NRI Elder Care and WhatsApp were all already paused and none moved.

**Lipoma closes as the cheapest line on both measures.** ₹3,493.24 for **102 calls
at ₹34.25**, and - new this refresh - the cheapest 20-second call on the account at
**₹166.34**, taking that title from Pain Management (₹211.48). Over the whole month
everything except Lipoma cost ₹56.70 a call.

**The 20-second rate rose, and it is the two new days that did it.** ₹203.83 →
**₹214.17**. The 29th and 30th together took ₹2,100.72 of call spend and produced
38 calls but only **5** that held twenty seconds - ₹420.14 each, double the month's
rate. Call volume was normal; call *quality* on those two days was not. The
per-call-placed rate barely moved (₹51.08 → ₹51.46).

**Meta revised 28 September up by ₹4.53** after the last publication (Autism
+₹0.74, Pain Management +₹0.77, Lipoma +₹3.02); no call counts moved. Days 4-27
did not change at all.

### Final September per-campaign

| Campaign | spend | calls | per call | 20s | per 20s | 60s |
|---|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 | 32 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | **₹166.34** | 6 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 | 4 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 | 4 |
| Kukatpally (one-day test) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 | 1 |
| NRI Elder Care (website) | ₹2,686.81 | — | — | — | — | — |
| NRI + Bengaluru (WhatsApp) | ₹5,924.79 | — | — | — | — | — |

**Only Pain Management is still ACTIVE at Meta** (`LIVE` is now just that one;
Lipoma has since been paused). Note that ACTIVE is a status, not delivery - see
below.

**Outside this report's scope: the account kept running into October and then
stopped.** It delivered 1-24 October (roughly ₹990/day falling to ₹600/day) and
has spent **nothing since 24 Oct 2026**. None of that is on the page, because the
page is September-only by design. If the client wants October, it needs a second
tab or a second report - say so rather than quietly widening the scope.

**Read the headline carefully - the whole improvement is the new campaign:**

| | 4-22 | 4-24 | 4-26 | 4-27 | 4-28 | **4-30** |
|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹194.87 | ₹226.53 | ₹217.69 | ₹213.69 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49-₹53;
read it as flat. Lipoma is still holding the average down on its own.
Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic and the NRI + Bengaluru campaign optimised for WhatsApp conversations, so
both sit outside every per-call figure.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each -
unchanged, it was already paused before the 29th. Meta also reports 27 first
replies, 13 conversations past one message and 5 past three. (The `depth_5` key
is no longer returned at all, so the "3 past five" figure from the previous
refresh can no longer be reproduced - do not restate it as current.) Bengaluru
buys a conversation for ₹160.80 against Gulf's ₹273.88. None of that is on the
page; the `DAILY` row format has no field for messaging depth.

**18 September was a near-total stop** - the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal afterwards.

**Reconciliation.** Campaign sums equal the account's own `level: "ad_account"`
daily totals on **both spend and impressions for all 26 delivering days**, to the
paisa. Every 20s/60s/tapped division landed on a whole number, and the sum of the
daily derivations equals the derivation from the undated period pull for all
seven campaigns.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the live part-day, excluded from every headline, and `YDAY` the last
complete day, which is what the card below the band reads. Both are plain constants —
move them together on every refresh, or the card will silently show a stale day.
**With September closed, `SNAP_DAY` is `""`**: no row matches it, so nothing is
excluded, and the card re-titles itself "Last full day" instead of "Yesterday".
Set it back to a real date the moment the report covers a still-accruing day.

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
