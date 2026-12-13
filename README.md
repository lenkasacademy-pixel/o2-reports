# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (1–30 Sep; delivery ran 4–30). The month is **complete** —
there is no live part-day left in it. The account itself has been dark since 24 Oct.

## What it shows

- Amount spent, calls placed, and how many calls lasted 20s / 60s.
- A duration funnel: placed → 20s+ → 60s+, with the true cost of each.
- Daily spend split by campaign (stacked bars), calls placed (solid line) and
  calls over 20s (dashed line).
- A day-by-day matrix of **which campaign each call came from**.
- Per-campaign totals including cost per 20-second call.
- A last-day card with that day's billed amount, calls, 20s calls and cost per call,
  broken out by campaign. It is headed **Yesterday** while a live part-day is in the
  data and **Final day** once the month has closed, which is what it shows now.

## Snapshot

Frozen **13 Dec 2026, 8:00 am IST**. **September is now complete (1–30)**, every day on
the page is settled, and nothing is held back as a part-day — so `SNAP_DAY` is empty
and the old "Yesterday" card now reads **Final day · 30 Sep**.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The two days that closed the month.** 29 Sep settled at ₹1,056.20 for 20 calls
(₹52.81 each, 3 over 20s) — it was a ₹71.22 part-day with 3 calls when last published,
which is exactly why part-days are excluded. 30 Sep took ₹1,044.52 for 18 calls
(₹58.03 each, 2 over 20s). Only Pain Management and Lipoma were still running.

**The account has been dark since 24 October.** That is outside this report's scope,
but it is the first thing to say if the client asks why nothing has moved. 1–24 Oct
spent ₹18,476.76 across 21 delivering days and Meta has billed nothing since. Only
two campaigns ever ran in that window, and both were dearer per call than in September:

| 1 Oct – 13 Dec | spend | calls | cost per call |
|---|---|---|---|
| Pain Management (reads ACTIVE) | ₹14,020.41 | 162 | **₹86.55** |
| Lipoma Removal (PAUSED) | ₹4,456.35 | 111 | ₹40.15 |

Pain Management is the only campaign still ACTIVE at Meta, and it has not delivered
since 24 Oct. **October is deliberately not on the page** — the report is September
only and has no month tab bar. Adding October is a scope decision for a human, not
something a refresh should do silently.

## Where September finished

| Campaign | Status | Spend | Calls | Each | 20s+ | Per 20s | 60s+ |
|---|---|---|---|---|---|---|---|
| Pain Management | ACTIVE | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 | 32 |
| Lipoma Removal | PAUSED | ₹3,493.24 | 102 | **₹34.25** | 21 | **₹166.34** | 6 |
| Endoscopy · 6 km | PAUSED | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 | 4 |
| Autism | PAUSED | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 | 4 |
| Kukatpally · Clean v2 | PAUSED | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 | 1 |
| **Call campaigns** | | **₹22,488.01** | **437** | **₹51.46** | **105** | **₹214.17** | **47** |
| NRI Elder Care (web) | PAUSED | ₹2,686.81 | — | — | — | — | — |
| NRI + Bengaluru (WhatsApp) | PAUSED | ₹5,924.79 | — | — | — | — | — |

**Lipoma finished the cheapest line in the month, and by a wide margin** — ₹34.25 a
call against ₹56.70 for everything else, and the cheapest 20-second call too
(₹166.34). It ran only nine days, 22–30 Sep. Keep both rows in front of the client:
including Lipoma the account sits at ₹51.46 a call, excluding it ₹56.70 (84 calls over
20s, ₹226.13 each). Per-call figures cover **call campaigns only**: NRI Elder Care
drives website traffic and the NRI + Bengaluru campaign optimised for WhatsApp
conversations, so both sit outside every per-call figure.

**What moved since the 4–28 Sep cut.** Cost per call ₹51.08 → ₹51.46; cost per
20-second call ₹203.83 → ₹214.17. The two closing days added ₹2,100.72 of call spend
but only 5 more calls that held 20 seconds, which is the whole of that rise. Meta also
revised 28 Sep up by ₹4.53 after publication (Autism +₹0.74, Pain +₹0.77, Lipoma
+₹3.02); no call counts moved. Across every refresh recorded here the per-call rate
has stayed inside ₹49–₹53 — read it as flat.

**The minute-long call closed at ₹478.47** (47 of them), against ₹203.83 → ₹214.17 for
the 20-second one. Pain Management holds callers best in absolute terms (32 of the 47),
Endoscopy worst (₹865.24 each).

**Endoscopy closed** at ₹3,460.95 for 66 calls (₹52.44 each) but only 12 held twenty
seconds, **₹288.41 per real conversation** — the dearest of the call campaigns bar the
one-day Kukatpally test. **Autism closed** at ₹2,131.13 for 42 calls (₹50.74), its last
day the 28th at ₹41.29.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody ever explained
it; delivery was normal from the 19th to the end of the month.

**WhatsApp closed unchanged** at ₹5,924.79 for **27 conversations**, ₹219.44 each —
identical to the last cut, so nothing has been re-attributed. Meta still reports 29
total messaging connections, 27 first replies, 13 conversations past one message and
5 past three; it no longer returns a `messaging_user_depth_5_message_send` key, so the
earlier "3 past five" figure can no longer be reproduced and has been dropped. None of
this is on the page — the `DAILY` row format has no field for messaging depth.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the live part-day and `YDAY` the last complete day, which is what the
last-day card reads. Both are plain constants — move them together on every refresh,
or the card will silently show a stale day.

**September is closed, so `SNAP_DAY` is now `""`** and `YDAY` is `2026-09-30`. An empty
`SNAP_DAY` means no row is held out of the totals and the card is headed *Final day*
rather than *Yesterday*; the page decides that itself from `snapLive`, which checks
whether `SNAP_DAY` is non-empty **and** present in `DAILY`. If this report is ever
extended into a running month, put the part-day's date back in `SNAP_DAY` and the
part-day behaviour returns on its own. Never point `SNAP_DAY` at a settled day — that
would drop a real day out of every headline.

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
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer,
  data-block comment)
  and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
