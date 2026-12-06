# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4–30 Sep; 4 Sep was the first day with delivery).
The month is now closed, so the page carries no part-day.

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

Frozen **6 Dec 2026, 8:10 am IST**. **September 2026 is now complete and fully
settled**, so the page covers **4–30 Sep with no part-day at all** — for the first
time every figure on it is Meta's final number and nothing is held out of a headline.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The two days the last cut could not show are nearly the whole change.** 29 and
30 September settled at ₹1,056.20 (20 calls) and ₹1,044.52 (18 calls) — together
₹2,100.72 and 38 calls, every rupee of it Pain Management and Lipoma. The rest of
the month barely moved: 4–28 Sep came back **₹4.53** dearer than published
(₹28,994.36 → ₹28,998.89) and **not one call count changed**.

**The 29th is the whole case for excluding part-days.** Published as a live
part-day it read ₹71.22 for 3 calls. Settled, it is ₹1,056.20 for 20. A headline
built on that row would have reported a collapse in spend that never happened.
Keep `SNAP_DAY` doing its job.

**What the extra two days did to the rates.** Cost per call placed ₹51.08 →
**₹51.46**. Cost per 20-second call ₹203.83 → **₹214.17** — the 29th and 30th
bought 38 calls but only 5 that held twenty seconds, so the duration rate took the
entire hit while the per-call rate hardly moved. Across every refresh recorded
here the per-call rate has stayed inside ₹49–₹53; read it as flat.

**Only Pain Management and Lipoma ran past the 28th, and they close the month as
the two extremes.** Pain Management is the dearest call line at ₹58.11 but holds
callers best — 61 of its 222 calls (27%) reached twenty seconds and 32 reached
sixty. Lipoma is the cheapest at ₹34.25 and stayed cheapest to the last day
(₹35.17 on the 30th), but only 21 of its 102 calls held twenty seconds.

**Final per-campaign close for September:**

| Campaign | Spend | Calls | Per call | 20s+ | 60s+ |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | 32 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | 6 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | 4 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | 4 |
| Kukatpally (one-day test) | ₹502.22 | 5 | ₹100.44 | 1 | 1 |
| NRI Elder Care (website) | ₹2,686.81 | — | — | — | — |
| NRI + Bengaluru (WhatsApp) | ₹5,924.79 | — | — | — | — |

**Autism and Endoscopy both closed paused**, as the last cut expected. Autism
finished at ₹2,131.13 for 42 calls (₹50.74) — it spent nothing after the 28th.
Endoscopy closed at ₹3,460.95 for 66 calls (₹52.44) with only 12 holding twenty
seconds, **₹288.41 per real conversation** — the dearest of the call campaigns bar
the one-day Kukatpally test.

**At Meta today only Pain Management is still ACTIVE** — Lipoma has since been
paused, so `LIVE` is now `Set([4])` alone, not `Set([4, 6])`.

**Lipoma held the average down all month on its own.** Excluding it the account
sits at **₹56.70** a call and ₹226.13 per 20-second call. Keep both rows in front
of the client.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has ever
explained it; delivery was normal either side.

**WhatsApp closed paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each.
Meta also reports how far each went: 27 first replies, 13 conversations past one
message, 5 past three, 3 past five — and every one of the deep ones is the Gulf
ad set. Bengaluru buys a conversation for ₹160.80 against Gulf's ₹273.88. None of
that is on the page: the `DAILY` row format has no field for messaging depth.

**The account did not stop at the end of September.** It spent again from 1 Oct
onward and was still spending into late October. That is deliberately **out of
scope** — this page is September only, and widening it silently would change what
every headline on it means. If the client wants October, add a month tab the way
`halcyon-reports` does rather than stretching this one.

**Read the headline carefully — Lipoma is doing the work:**

| | 4–22 | 4–24 | 4–27 | 4–28 | **4–30 final** |
|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹49.39 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹52.64 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹181.34 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹194.87 | ₹217.69 | ₹213.69 | **₹226.13** |

Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic and the NRI + Bengaluru campaign optimised for WhatsApp conversations, so
both sit outside every per-call figure.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the part-day, when the data has one, and `YDAY` the last complete
day, which is what the Yesterday card reads. Both are plain constants — move them
together on every refresh, or the card will silently show a stale day.

**Now that September has closed, `SNAP_DAY` is `null`.** There is no unsettled day
left to hold out, so nothing is excluded from any total and the page says so
instead of naming a part-day: the card re-titles itself *"The month's last day"*
and reads *"September is closed - every figure on this page is final"*. If this
page is ever pointed at a running month again, set `SNAP_DAY` back to that day and
the part-day guard switches itself on. Do **not** set it to the last settled day —
that would silently drop a final day out of every headline.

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
