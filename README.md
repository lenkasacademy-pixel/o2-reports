# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).

## What it shows

- Amount spent, calls placed, and how many calls lasted 20s / 60s.
- A duration funnel: placed → 20s+ → 60s+, with the true cost of each.
- Daily spend split by campaign (stacked bars), calls placed (solid line) and
  calls over 20s (dashed line).
- A day-by-day matrix of **which campaign each call came from**.
- Per-campaign totals including cost per 20-second call.
- A **last-complete-day** card with that day's billed amount, calls, 20s calls
  and cost per call, broken out by campaign. It is titled "Yesterday" while a
  part-day is present and "Final day" once `SNAP_DAY` is `null`.

## Snapshot

Frozen **10 Dec 2026, 8:10 am IST**. **September is closed**: the window is the
full 4-30 Sep and every day in it has settled, so there is no part-day to exclude
and `SNAP_DAY` is `null`.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The two days that were still open at the last cut have landed, and the month
ends on Pain Management and Lipoma alone.**

| | spend | calls | each | 20s |
|---|---|---|---|---|
| 29 Sep · Pain Management | ₹669.68 | 9 | ₹74.41 | 1 |
| 29 Sep · Lipoma | ₹386.52 | 11 | ₹35.14 | 2 |
| 30 Sep · Pain Management | ₹587.29 | 5 | ₹117.46 | 0 |
| 30 Sep · Lipoma | ₹457.23 | 13 | ₹35.17 | 2 |

The 29th settled at ₹1,056.20 for 20 calls (₹52.81) and the 30th at ₹1,044.52 for
18 calls (₹58.03). Both are ordinary; neither changes the shape of the month.
Meta also revised 28 Sep up by ₹4.53 after publication (Autism +₹0.74, Pain +₹0.77,
Lipoma +₹3.02) with no call counts moving.

**The 20-second call got dearer in the last two days, the placed call barely moved.**
Cost per call placed went ₹51.10 (4-28, as it reconciles today) → **₹51.46** (4-30).
Cost per 20-second call went ₹203.87 → **₹214.17**, and the minute-long call
₹443.20 → **₹478.47**. The last two days bought ₹2,100.72 of call spend for 38 more
placed calls but only 5 more that held twenty seconds. On a two-day sample that is
noise, not a trend — but it is the whole of the move in the headline duration rates.

**Final campaign standings for September.**

| Campaign | spend | calls | per call | 20s | per 20s call | days |
|---|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 | 21 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | **₹166.34** | 9 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 | 5 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 | 6 |
| Kukatpally (one-day test) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 | 1 |
| NRI Elder Care (website) | ₹2,686.81 | — | — | — | — | 7 |
| NRI + Bengaluru (WhatsApp) | ₹5,924.79 | — | — | — | — | 11 |

**Lipoma finished cheapest on both measures** — ₹34.25 a placed call and ₹166.34 a
20-second call — across all nine days it ran. It is still holding the average down
on its own: excluding it the account sits at **₹56.70** a call and ₹226.13 per
20-second call. Keep both rows in front of the client.

**Pain Management is the only campaign Meta still reports ACTIVE**, and it is the
only index left in `LIVE`. Lipoma now reads PAUSED. Over the month Pain Management
had the best 60-second rate of the call lines (₹403.14, 32 of its 222 calls) — its
calls hold longest even though it is not the cheapest.

**The account kept running into October, outside this report's scope.** It spent
**₹18,476.76 across 21 days, 1-24 Oct**, and has billed nothing since 24 Oct.
The scope here is September only, so none of that is on the page. If the client
wants October, it needs its own window — do not stretch the September tab over it.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each —
unchanged from the last cut. Depth today: 29 total messaging connections, 27 first
replies, 13 conversations past one message, 5 past three. The
`messaging_user_depth_5_message_send` key no longer comes back at all, so the
"3 past five" figure in the previous cut cannot be reproduced; treat it as
unavailable rather than zero. None of this is on the page — the `DAILY` row format
has no field for messaging depth.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal for the rest of the month.

**6 September books 2 calls on ₹0.00 spend** (delayed attribution). It yields no
derivable durations — recorded as 0 and treated as unknown, not as a real zero.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a part-day**,
and `YDAY` the last complete day, which is what the day card reads. Both are plain
constants — move them together on every refresh, or the card will silently show a
stale day. **Set `SNAP_DAY` to `null` when the whole window has settled**, as it is
now: September closed on the 30th, so excluding a day from the totals would drop a
real, final day. The page guards on `SNAP_DAY` being falsy in three places (the
totals filter, the day card's sub-line and the "so far" tag), so `null` is safe.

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
- **Watch the row cap: it silently drops campaigns off the end.** On the 10 Dec
  refresh, asking for all 7 campaigns × 30 days returned every campaign except
  **Lipoma** — no error, just a missing campaign worth ₹3,493.24. The account
  reconciliation is what caught it (campaign sums were ₹3,493.24 short of the
  account's own total). Split the `object_ids` so each call stays well under 200
  campaign-days, check every id came back, **and always reconcile against a
  `level: "ad_account"` pull with `time_increment: "1"` on both spend and
  impressions, per day.**
- **List campaigns with ARCHIVED and DELETED included** (`effective_status IN
  [...]`), the same way `halcyon-reports` does. The 10 Dec listing turned up
  `O2 Guardian | NRI Elder Care | CTWA | v1` (`120251798076370695`), ARCHIVED with
  ₹0 spend and no impressions in September. It is deliberately **not** in `CAMPS` —
  add it the day it spends, appended to the end so no historical row re-labels
  itself.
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
