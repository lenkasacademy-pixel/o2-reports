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

Frozen **27 Dec 2026, 8:08 am IST**, covering **4–30 Sep — the complete month,
with every day settled**. There is no part-day in this report any more, so
`SNAP_DAY` is the empty string and nothing is excluded from the headline.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The account has been dark since 24 October 2026.** It kept running through
October at a lower level and then stopped: the last day with any spend on
`924502380456661` is 24 Oct (₹177.18). Nothing has been billed since. September
is therefore closed and will not move again — this report is final unless the
client restarts the account. Pain Management still reads ACTIVE at Meta (it is
the only one that does); everything else is PAUSED.

**September closed at ₹51.46 a call, slightly dearer than the 4–28 cut read.**
The last published snapshot stopped at 28 Sep and quoted ₹51.08. The two days
that have been added since are both a little above that line, so the month
settles marginally higher:

| | 4–26 | 4–27 | 4–28 (last published) | **4–30 (final)** |
|---|---|---|---|---|
| Cost per call placed | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |

Across every refresh recorded here the per-call rate stayed inside ₹49–₹53; read
it as flat. The 20-second rate drifted up at the end because the last two days
bought calls that did not hold.

**What moved since the 29 Sep snapshot** (three months of settling, all of it small):

- **29 Sep was published as a ₹71.22 part-day with 3 calls. It settled at
  ₹1,056.20 for 20 calls** — Pain Management ₹669.68 / 9 and Lipoma ₹386.52 / 11.
  This is exactly the trap the part-day rule exists for: the live read was 7% of
  the real day.
- **30 Sep is new:** ₹1,044.52 for 18 calls — Pain Management ₹587.29 / 5
  (its worst rate of the month at ₹117.46) and Lipoma ₹457.23 / 13.
- **28 Sep was revised up ₹4.53** (Autism +₹0.74, Pain +₹0.77, Lipoma +₹3.02),
  with impressions up 91 across the three. No call counts moved.
- Nothing else in the month changed by a paisa. Autism, NRI Elder Care,
  Kukatpally, Endoscopy and WhatsApp all reconcile to their previously published
  figures exactly.

**Final per-campaign standings (call campaigns, ex-GST):**

| Campaign | spend | calls | each | 20s | per 20s |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | ₹166.34 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 |
| Kukatpally (one day) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 |

**Lipoma finished as the cheapest line by a wide margin** — ₹34.25 a call against
₹56.70 for everything else, and it held that lead on every single one of its
nine days. It ran 22–30 Sep only. **Pain Management carried the month** (222 of
437 calls) and has the best duration profile in absolute terms: 61 of its calls
held twenty seconds, more than every other campaign combined.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each —
unchanged from the last snapshot, as is the depth breakdown (27 first replies,
13 past one message, 5 past three, 3 past five, every deep one in the Gulf ad
set). Bengaluru buys a conversation for ₹160.80 against Gulf's ₹273.88. None of
that is on the page; the `DAILY` row format has no field for messaging depth.

Per-call figures cover **call campaigns only**: NRI Elder Care (₹2,686.81) drives
website traffic and the NRI + Bengaluru campaign optimised for WhatsApp
conversations, so both sit outside every per-call figure.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody ever
explained it; delivery was normal on either side of it.

**Reconciliation at this refresh was exact.** Campaign day-sums equal the
`level: "ad_account"` daily totals on spend *and* impressions for all 26 days
with delivery, and each campaign's day-sums equal its own Meta period totals on
spend, calls, 20s, 60s, taps, impressions and link clicks. No gaps, no drift.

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
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer)
  and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
