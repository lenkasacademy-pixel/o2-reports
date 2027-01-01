# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).
The month is complete and fully settled. The account also delivered in October 2026 -
see the note under *Snapshot* - which this report does not cover.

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

Frozen **1 Jan 2027, 8:06 am IST**, covering **4-30 September** - the month is
complete, so every day in the data is settled and there is no part-day held out.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

> **September is closed, and `SNAP_DAY` is now `null`.** The part-day guard exists
> to stop an unsettled day setting a headline number; with the month over there is
> no such day, so holding one out would have dropped a real, settled day from the
> totals instead. Set `SNAP_DAY` back to a date the day this report tracks a live
> month again - the render code already branches on it.

> **The account kept running after this report's scope ends.** October 2026 took
> **₹18,476.76 on 283,130 impressions**; November and December returned no rows at
> all. The page still says "September 2026 only" and that is still true, but a
> client reading it is now three months behind the account. Deciding whether to add
> an October tab (the way `halcyon-reports` does months) is a scope call for a human,
> not something a refresh should do on its own.

**The last two days settled, and they are the whole of the change.** 29 Sep closed
at ₹1,056.20 for 20 calls (₹52.81 each) and 30 Sep at ₹1,044.52 for 18 calls
(₹58.03). The previously published 4-28 cut barely moved: spend settled up
₹4.53 in total and the call, 20s and 60s counts for those days are unchanged at
399 / 100 / 46. So cost per call placed went ₹51.08 (4-28) → **₹51.46 (4-30)**
and the 20-second call ₹203.83 → **₹214.17**, both moved by the two new days
rather than by revision.

**Only Pain Management is still ACTIVE at Meta; Lipoma is now PAUSED.** `LIVE` is
down to `{4}`. Final per-campaign totals over 4-30 Sep:

| Campaign | spend | calls | each | 20s | per 20s | 60s |
|---|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 | 32 |
| WhatsApp (msg) | ₹5,924.79 | — | — | — | — | — |
| Lipoma Removal | ₹3,493.24 | 102 | ₹34.25 | 21 | ₹166.34 | 6 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 | 4 |
| NRI Elder Care (web) | ₹2,686.81 | — | — | — | — | — |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 | 4 |
| Kukatpally | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 | 1 |

**Lipoma finished as the cheapest line per call placed** - ₹34.25 over 102 calls,
against ₹56.70 for every other call campaign together. It held the average down
on its own all month; keep both rows in front of the client. It is also the
second-cheapest per 20-second call (₹166.34), behind nothing.

**Endoscopy and Autism both closed paused**, at ₹52.44 and ₹50.74 a call. Endoscopy's
20-second rate (₹288.41) stays the dearest of the call campaigns bar the one-day
Kukatpally test - its calls skew short.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each.
This pull also returns 27 first replies, 13 conversations past one message and 5
past three; the depth-5 key is **no longer returned at all** (it read 3 on the
September pull), so treat that one as unreported rather than zero. Bengaluru
still buys a conversation more cheaply than Gulf. None of this is on the page -
the `DAILY` row format has no field for messaging depth.

**Read the headline carefully - Lipoma is doing the work:**

| | 4-22 | 4-24 | 4-26 | 4-28 | 4-30 |
|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹49.39 | ₹52.12 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹52.64 | ₹56.01 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹181.34 | ₹209.78 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹194.87 | ₹226.53 | ₹213.69 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49-₹53;
read it as flat. Per-call figures cover **call campaigns only**: NRI Elder Care
drives website traffic and the NRI + Bengaluru campaign optimised for WhatsApp
conversations, so both sit outside every per-call figure.

**18 September was a near-total stop** - the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal for the rest of the month.

**Reconciliation.** Campaign sums equal the `level: "ad_account"` daily totals on
**both spend and impressions for all 26 delivering days, to the paisa**, and the
month total agrees at ₹31,099.61. Every 20s/60s/taps division landed on a whole
number, and each campaign's day rows sum to Meta's own period totals.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a part-day**,
and `YDAY` the last complete day, which is what the Yesterday card reads. Both are
plain constants - move them together on every refresh, or the card will silently show
a stale day. While the reported month is closed `SNAP_DAY` is `null`: nothing is held
out of the totals, the "so far" tag never renders, and the Yesterday card says the
month is complete instead of naming a day that is still counting.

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
