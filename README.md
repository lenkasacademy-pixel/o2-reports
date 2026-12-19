# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (from 4 Sep, the first day with delivery).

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

Frozen **19 Dec 2026, 8:06 am IST**, covering the **complete month, 4-30 Sep**.
September closed long ago, so there is no part-day and `SNAP_DAY` is empty.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**This refresh closes the month.** The previous published cut stopped at 28 Sep
with the 29th as a live part-day. The 29th and 30th are now settled and included,
and Meta revised 28 Sep up by ₹4.53 after publication (Autism +₹0.74, Pain +₹0.77,
Lipoma +₹3.02); no call counts moved on that day.

| | 4-28 (previous) | 4-30 (now) |
|---|---|---|
| Ad spend | ₹28,994.36 | **₹31,099.61** |
| Total billed | ₹34,213.34 | **₹36,697.54** |
| Calls placed | 399 | **437** |
| Cost per call placed | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹203.83 | **₹214.17** |
| Cost per 60-second call | — | **₹478.47** |

**The last two days were ordinary, and the 20-second rate is what moved.** The
29th took ₹1,056.20 for 20 calls (₹52.81 each, 3 over twenty seconds) and the 30th
₹1,044.52 for 18 calls (₹58.03 each, 2 over twenty seconds). Cost per call placed
barely shifted, ₹51.08 → ₹51.46, and stays inside the ₹49-₹53 band every refresh has
recorded — read it as flat. The 20-second figure rose more, ₹203.83 → ₹214.17,
because only 5 of those 38 closing calls held twenty seconds.

**Only Pain Management is still ACTIVE.** It closes September as the account's
main line at ₹12,900.47 for 222 calls (₹58.11 each) with 61 over twenty seconds
(₹211.48) and 32 over sixty (₹403.14) — the best 60-second share on the account at 14%.

**Lipoma is now PAUSED and closes as the cheapest line per call placed.**
₹3,493.24 for **102 calls at ₹34.25**, against ₹56.70 for everything else. But only
21 held twenty seconds (₹166.34) and 6 reached sixty (₹582.21), so its calls skew
short — keep both rows in front of the client.

**Autism and Endoscopy both ended paused.** Autism closes at ₹2,131.13 for 42 calls
(₹50.74), Endoscopy at ₹3,460.95 for 66 calls (₹52.44) but only 12 over twenty
seconds, **₹288.41 per real conversation** — the dearest of the call campaigns bar
the one-day Kukatpally test (₹502.22 for 5 calls).

Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic (₹2,686.81) and the NRI + Bengaluru campaign optimised for WhatsApp
conversations (₹5,924.79), so both sit outside every per-call figure.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it; delivery was normal either side of it.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each.
Meta also reports how far each went: 27 first replies, 13 conversations past one
message, 5 past three, 3 past five — and every one of the deep ones is the Gulf
ad set. Bengaluru buys a conversation for ₹160.80 against Gulf's ₹273.88. None of
that is on the page: the `DAILY` row format has no field for messaging depth.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the still-running part-day, if there is one, and `YDAY` the last
complete day, which is what the Yesterday card reads. Both are plain constants —
move them together on every refresh, or the card will silently show a stale day.
September is closed, so `SNAP_DAY` is now the empty string and nothing is held
out of the headlines; the Yesterday card says the month is complete instead of
naming a day that is still counting.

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
