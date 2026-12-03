# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (from 4 Sep, the first day with delivery, to 30 Sep).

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

Frozen **3 Dec 2026, 8:15 am IST**, data window **4-30 September — the month is now
complete**. Every day in the report is a settled day, so `SNAP_DAY` is `null`: there is
no part-day left to keep out of the totals.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**September closed on two ordinary days with only two campaigns left running.**
The 29th took ₹1,056.20 for 20 calls (₹52.81 each, 3 over twenty seconds) and the
30th ₹1,044.52 for 18 calls (₹58.03, 2 over twenty seconds) — Pain Management and
Lipoma and nothing else.

| | 29 Sep | 30 Sep |
|---|---|---|
| Pain Management | ₹669.68 · 9 calls · ₹74.41 | ₹587.29 · 5 calls · ₹117.46 |
| Lipoma | ₹386.52 · 11 calls · ₹35.14 | ₹457.23 · 13 calls · ₹35.17 |

**Pain Management ended the month badly and is the only campaign still ACTIVE at
Meta.** Its per-call rate ran ₹62.59 → ₹63.18 → ₹74.41 → **₹117.46** over its last
four days, the 30th on only 5 calls. It closes September at ₹12,900.47 for 222 calls,
₹58.11 each, but it still has the best durations on the account: 61 of its 222 calls
(27%) held twenty seconds, ₹211.48 each, and 32 reached a minute at ₹403.14 — the
cheapest minute-long call of any campaign here.

**Lipoma is paused, and it finished as the cheapest line on the account by a wide
margin**: ₹3,493.24 for **102 calls at ₹34.25**, against ₹56.70 for everything else.
Its daily rate never left ₹18-₹42 across nine days. On real conversations it is
cheapest too — 21 twenty-second calls at ₹166.34. Only 6 reached a minute (₹582.21),
so its calls do skew short.

**Small revisions this refresh.** Meta settled 28 Sep up by ₹4.53 after publication
(Lipoma +₹3.02, Pain +₹0.77, Autism +₹0.74); no call counts moved. The 29th, published
as a ₹71.22 part-day with 3 calls, settled at ₹1,056.20 and 20 calls.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each.
Meta also reports how far each went: 27 first replies, 13 conversations past one
message, 5 past three, 3 past five — and every one of the deep ones is the Gulf
ad set. Bengaluru buys a conversation for ₹160.80 against Gulf's ₹273.88. None of
that is on the page yet; the `DAILY` row format has no field for messaging depth.

**Read the headline carefully — Lipoma is what holds it down:**

| | 4-22 | 4-23 | 4-24 | 4-26 | 4-27 | 4-28 | 4-30 |
|---|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹51.03 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹53.24 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹184.36 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹191.08 | ₹194.87 | ₹226.53 | ₹217.69 | ₹213.69 | **₹226.13** |

Across every refresh recorded here the per-call rate has stayed inside ₹49-₹53;
read it as flat. The 20-second rate is the one that drifted, ₹181 → ₹214 over the
month, and the two closing days did most of the last leg. Keep both rows in front
of the client: excluding Lipoma the account sits at ₹56.70 a call. Per-call figures
cover **call campaigns only**: NRI Elder Care drives website traffic and the
NRI + Bengaluru campaign optimised for WhatsApp conversations, so both sit outside
every per-call figure.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal from the 19th to the end of the month.

**Outside this report's scope, the account has gone quiet.** O2 kept running into
October — ₹18,476.76 across 21 days from 1 to 24 Oct — and has **spent nothing since
24 October 2026**. Pain Management still reads ACTIVE at Meta; every other campaign
is PAUSED. The report is September-only by design, so none of that is on the page,
but it is the reason this refresh only closes the month rather than extending it.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the part-day, when there is one, and `YDAY` the last complete day,
which is what the Yesterday card reads. Both are plain constants — move them together
on every refresh, or the card will silently show a stale day. **When the window has no
part-day — as now, with September closed and the account dark since 24 Oct — set
`SNAP_DAY` to `null`.** The page then keeps every day in its totals and relabels the
card from "Yesterday" to "Last day of the month". Setting it to a real settled date
would silently drop that day from every headline.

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
  It became a set on 23 Sep when Lipoma started and WhatsApp was paused, and is back
  to a single member (Pain Management) now that Lipoma is paused. Keep it in step
  with the statuses or the "live" tag lies.
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer)
  and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
