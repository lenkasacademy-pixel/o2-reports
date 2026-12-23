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

Frozen **23 Dec 2026, 8:00 am IST**, covering **4-30 September** - the whole month,
every day of it settled. September closed nearly three months ago, so there is no
live part-day left to exclude: `SNAP_DAY` is `null` and `YDAY` is 30 Sep.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**What moved since the 29 Sep cut (4-28 Sep):**

- **29 September settled.** It was published as a ₹71.22 part-day with 3 calls; it
  closed at **₹1,056.20 for 20 calls** (₹52.81 each) - Pain Management ₹669.68/9,
  Lipoma ₹386.52/11. This is exactly the trap the part-day rule exists for: the
  published figure was 7% of the real day.
- **30 September is new:** ₹1,044.52 for 18 calls (₹58.03) - Pain Management
  ₹587.29/5, Lipoma ₹457.23/13.
- **28 September was revised up ₹4.53** (Autism +₹0.74, Pain +₹0.77, Lipoma +₹3.02)
  and +91 impressions. Call, 20s, 60s and tap counts all unchanged.
- **Days 4-27 did not move at all** - every day matches the previously published
  figure to the paisa, as a three-month-old month should.

| | 4-27 | 4-28 | **4-30** |
|---|---|---|---|
| Cost per call placed | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹217.69 | ₹213.69 | **₹226.13** |

**The two closing days were dear on duration, not on volume.** They placed 38 calls
between them at ₹55.28, in line with the month, but only 5 of those held twenty
seconds and only 1 held sixty. That is what pushes the 20-second rate from ₹203.83
to ₹214.17 - a quality effect in the last two days, not a price rise.

**Final per-campaign standings (full month):**

| Campaign | Spend | Calls | Each | 20s+ | Per 20s call |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | **₹166.34** |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 |
| Kukatpally (one day) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 |

**Lipoma finished cheapest on both measures** - ₹34.25 a placed call and ₹166.34 a
twenty-second call, against ₹56.70 and ₹226.13 for everything else. It ran only
nine days (22-30 Sep). Keep both the blended and the ex-Lipoma row in front of the
client: Lipoma is still holding the average down on its own.

**Only Pain Management is still ACTIVE at Meta; Lipoma is now PAUSED** (it was live
at the last cut), so `LIVE` is down to `new Set([4])`. Autism and Endoscopy remain
paused.

**Out of scope, but worth knowing:** this account kept spending into October -
₹18,476.76 across 1-24 Oct (21 days with delivery), after which it went dark and
has spent nothing in the 60 days since. That is outside this report's September scope and is deliberately
not on the page. If the client wants October, it needs a second tab, not an
extension of this one.

**WhatsApp stays paused** and unchanged at ₹5,924.79 for **27 conversations**,
₹219.44 each - it spent nothing after 24 Sep, so none of the figures in this
paragraph moved: 27 first replies, 13 conversations past one message, 5 past
three, 3 past five, every deep one in the Gulf ad set. Bengaluru buys a
conversation for ₹160.80 against Gulf's ₹273.88. None of that is on the page;
the `DAILY` row format has no field for messaging depth.

Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic (₹2,686.81, unchanged) and the NRI + Bengaluru campaign optimised for
WhatsApp conversations, so both sit outside every per-call figure.

**18 September was a near-total stop** - the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal for the rest of the month.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still accruing**;
`YDAY` is the last complete day, which is what the Yesterday card reads. Both are
plain constants — move them together on every refresh, or the card will silently
show a stale day. When the window has no live part-day left (a closed month pulled
months later, as now), set `SNAP_DAY = null`: nothing is then excluded from the
totals, nothing is tagged “so far”, and the Yesterday card says the month is closed
instead of naming a day that is still counting.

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
