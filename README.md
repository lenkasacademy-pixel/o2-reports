# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; the 4th is the first day with delivery).
The month is closed, so this is its final shape.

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

Frozen **8 Dec 2026, 10:30 am IST**, covering **4-30 September**. September is
closed and every day in it has long since settled, so **nothing is held out as a
part-day** on this cut (see `SNAP_DAY` below).
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**What this refresh changed.** The previous cut stopped at the 28th and held the
29th out as an unsettled part-day. Three days moved:

| | was | now |
|---|---|---|
| 28 Sep | ₹1,558.97 (32 calls) | ₹1,563.50 (32 calls) — Meta settled it up ₹4.53, no calls moved |
| 29 Sep | ₹71.22, 3 calls (part-day, excluded) | ₹1,056.20, 20 calls — settled and now counted |
| 30 Sep | not in the data | ₹1,044.52, 18 calls — new |

Nothing else in the month moved: the other 23 days match the previous cut to the
paisa on spend and impressions.

**The month closed dearer on duration, not on volume.** Cost per call placed
barely moved (₹51.08 → ₹51.46) but the 20-second call went ₹203.83 → ₹214.17 and
the 60-second call ₹443.10 → ₹478.47. The reason is the last two
days: the 29th and 30th bought 38 calls for ₹2,100.72 but only 5 of them held
twenty seconds and 1 held a minute. **Pain Management's 30th is the outlier** —
₹587.29 for 5 calls (₹117.46 each) and **not one of them reached twenty seconds**.
One day is not a trend, but it is the dearest day the campaign had in September.

| | 4-22 | 4-23 | 4-24 | 4-26 | 4-27 | 4-28 | **4-30** |
|---|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹51.03 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹53.24 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹184.36 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹191.08 | ₹194.87 | ₹226.53 | ₹217.69 | ₹213.69 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49-₹53 —
read it as flat. Lipoma is still holding the average down on its own; excluding it
the account sits at ₹56.70 a call. Keep both rows in front of the client.
Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic and the NRI + Bengaluru campaign optimised for WhatsApp conversations, so
both sit outside every per-call figure.

**Final per-campaign September position** (call campaigns, ex-GST):

| Campaign | spend | calls | each | 20s+ | per 20s | status now |
|---|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 | ACTIVE |
| Lipoma Removal | ₹3,493.24 | 102 | ₹34.25 | 21 | ₹166.34 | PAUSED |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 | PAUSED |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 | PAUSED |
| Kukatpally (1 day) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 | PAUSED |

**Lipoma finished the cheapest line per call placed by a wide margin** — ₹34.25
against ₹56.70 for everything else — and it is also the cheapest per 20-second
call. It is now PAUSED, so `LIVE` is down to `{4}` (Pain Management alone).

**Out of scope but worth knowing: the account has not spent since 24 October 2026.**
October ran at a lower daily rate (₹177-₹1,814 a day, two gaps) and then stopped.
Nothing after 30 Sep is on this page, because the page is a September report — but
do not read the "ACTIVE" tag on Pain Management as "spending today". If the client
wants October, that is a second month tab, not an edit to this one.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each —
unchanged from the previous cut. Meta also reports how far each went: 27 first
replies, 13 conversations past one message, 5 past three. (The past-five figure of
3 from the previous cut no longer comes back as a key; treat it as unavailable
rather than zero.) Bengaluru buys a conversation for ₹160.80 against Gulf's
₹273.88. None of that is on the page: the `DAILY` row format has no field for
messaging depth.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the part-day to hold out of every headline and `YDAY` the last
complete day, which is what the Yesterday card reads. Both are plain constants —
move them together on every refresh, or the card will silently show a stale day.

**`SNAP_DAY` is now `null`.** September is closed: there is no unsettled day in
scope, so holding one out would wrongly drop a real day from the headline. With
`null` the filter passes everything through, the day table prints no "so far" tag,
and the card titles itself *Last day* and says the month is settled instead of
naming a day that is still counting. **If this report is ever pointed at a month
that is still running, set `SNAP_DAY` back to that month's live date** — the guard
is wired up and waiting, not removed.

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
