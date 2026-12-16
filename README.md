# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep is the first day with delivery).
The month is complete and settled.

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

Frozen **16 Dec 2026, 8:00 am IST**. **September is closed**: the window is now
the complete month, 4–30 Sep, every day of it settled. There is no part-day left
inside the scope, so `SNAP_DAY` is `""` and nothing is excluded from the
headlines; `YDAY` is `2026-09-30` and the card that used to read *Yesterday* now
reads *Final day*.

Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. **₹51.46 per call placed** and
**₹214.17 per call that actually held 20 seconds** (call campaigns only, ex-GST).

**What the last two days added.** The 29th was a part-day worth ₹71.22 and 3 calls
when the previous snapshot was taken; settled, it is **₹1,056.20 for 20 calls**.
The 30th, which was not in the data at all, is **₹1,044.52 for 18 calls**. Between
them they are 38 of the month's 437 calls. Meta also revised 28 Sep up by ₹4.53
(Autism +₹0.74, Pain +₹0.77, Lipoma +₹3.02) with no call counts moving — the same
small upward settling seen on the 27th last time.

**The headline rates moved, and the part-day is why.** Against the published
4–28 Sep cut the per-call rate went ₹51.08 → **₹51.46** and the 20-second call
₹203.83 → **₹214.17**. The 20-second number moved most: the last two days placed
38 calls but only 5 of them held twenty seconds, well under the month's 24%.

| | 4–27 | 4–28 (published) | 4–30 (now) |
|---|---|---|---|
| Cost per call placed | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹217.69 | ₹213.69 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49–₹53;
read it as flat. **Lipoma is still holding the average down on its own** — it
closes September at ₹3,493.24 for **102 calls at ₹34.25**, against ₹56.70 for
everything else. Keep both rows in front of the client.

**Final campaign statuses.** Only **Pain Management** is still ACTIVE at Meta, so
`LIVE` is now `new Set([4])`. **Lipoma is PAUSED** — it was live at the last
snapshot and is the only status to change. Autism, Endoscopy, Kukatpally, NRI
Elder Care and the WhatsApp campaign are all paused. Final per-campaign
September figures:

| Campaign | Spend | Calls | Each | 20s | 60s |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | 32 |
| Lipoma Removal | ₹3,493.24 | 102 | ₹34.25 | 21 | 6 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | 4 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | 4 |
| Kukatpally (1-day test) | ₹502.22 | 5 | ₹100.44 | 1 | 1 |
| NRI Elder Care (web) | ₹2,686.81 | — | — | — | — |
| NRI + Bengaluru (WhatsApp) | ₹5,924.79 | — | — | — | — |

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each —
re-pulled this refresh and unchanged. Depth is unchanged too: 27 first replies,
13 conversations past one message, 5 past three. None of that is on the page; the
`DAILY` row format has no field for messaging depth.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it; delivery was normal either side of it.

**Out of scope, but worth knowing:** the account went on spending after September
— **₹18,476.76 in October** across 283,130 impressions — and then stopped; there
is no November or December delivery. This report is September only by design, so
October is not in it. If the client wants October, it is a second month tab or a
second page, not a change to this one.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a
part-day**, and `YDAY` the last complete day, which is what the card reads. Both
are plain constants - move them together on every refresh, or the card will
silently show a stale day. **When the month is closed, set `SNAP_DAY` to `""`**:
nothing is then excluded from the headlines, no row gets the *so far* tag, and
the card re-titles itself *Final day*. Never leave a settled day in `SNAP_DAY` -
it would quietly drop a full day of spend and calls out of every headline.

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
