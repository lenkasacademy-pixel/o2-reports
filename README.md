# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).
October's Rs 18,476.76 is deliberately not here - see the Snapshot section.

## What it shows

- Amount spent, calls placed, and how many calls lasted 20s / 60s.
- A duration funnel: placed → 20s+ → 60s+, with the true cost of each.
- Daily spend split by campaign (stacked bars), calls placed (solid line) and
  calls over 20s (dashed line).
- A day-by-day matrix of **which campaign each call came from**.
- Per-campaign totals including cost per 20-second call.
- A **last-day** card with that day's billed amount, calls, 20s calls and cost per
  call, broken out by campaign. It is headed *Yesterday* while a refresh has a live
  part-day and *Final day* once the month is closed (`SNAP_DAY === null`).

## Snapshot

Frozen **29 Dec 2026, 8:00 am IST**, covering **4-30 Sep** - September is closed and
every day in it is fully settled, so for the first time this report has no part-day
and nothing is held out of the headline.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**This refresh closed the month: the 29th and 30th were added and the 29th grew
fifteen-fold.** At the 29 Sep snapshot the 29th was a part-day worth Rs 71.22 across
3 calls. Settled, it is Rs 1,056.20 across 20 calls - Pain Management went
Rs 43.37 -> Rs 669.68 (1 call -> 9) and Lipoma Rs 27.85 -> Rs 386.52 (2 calls -> 11).
That is the clearest evidence yet for the part-day rule: publishing the 29th as it
stood would have shown a collapse that never happened. The 28th also settled up by
Rs 4.53 in total (Autism +Rs 0.74, Pain +Rs 0.77, Lipoma +Rs 3.02); no call counts moved.
Every other one of the 55 previously published rows is unchanged to the paisa.

| 30 Sep (final day) | spend | calls | each | 20s |
|---|---|---|---|---|
| Lipoma | Rs 457.23 | 13 | Rs 35.17 | 2 |
| Pain Management | Rs 587.29 | 5 | Rs 117.46 | 0 |

**Both headline rates rose when the month closed**, because the two added days were
dearer than the month behind them: cost per call Rs 51.08 -> **Rs 51.46**, the
20-second call Rs 203.83 -> **Rs 214.17**. Read the per-call rate as flat - across
every refresh recorded here it has stayed inside Rs 49-53.

**Final campaign standings (4-30 Sep, call campaigns):**

| Campaign | spend | calls | each | 20s+ | per 20s call |
|---|---|---|---|---|---|
| Lipoma Removal | Rs 3,493.24 | 102 | **Rs 34.25** | 21 | Rs 166.34 |
| Autism | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 |
| Endoscopy | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 |
| Pain Management | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 |
| Kukatpally (one-day test) | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 |

**Lipoma finished cheapest per call placed and it is not close** - Rs 34.25 against
Rs 56.70 for every other call campaign combined. Excluding it the account sits at
Rs 56.70 a call and Rs 226.13 per 20-second call. Keep both rows in front of the client.
Pain Management still has the highest share of calls that last (61 of 222, 27%).

**The account has been dark since 31 October and this report does not cover it.**
October spent **Rs 18,476.76** on 283,130 impressions and is not in the page at all -
scope here is September only. November and December are Rs 0.00. Only
`O2 Health Hub | Pain Management | Calls | Sep 2026` is still ACTIVE at Meta; it has
served nothing for two months. **Whether to add an October tab (or a second report)
is a human decision** - it is a structural change this file's single-month shape does
not support, and nobody should add it silently.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44 each -
unchanged from the previous cut and confirmed against a fresh pull of
`results` / `onsite_conversion.messaging_conversation_started_7d`. Meta's depth
breakdown (27 first replies, 13 past one message, 5 past three, 3 past five, all of
the deep ones in the Gulf ad set) is also unchanged. None of it is on the page; the
`DAILY` row format still has no field for messaging depth.

**18 September was a near-total stop** - the whole account spent Rs 6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody ever explained
it; delivery was normal either side of it.

**A note on the page's vocabulary.** The "Yesterday" card and the "so far" tag were
built for a same-day snapshot. With the month closed there is no part-day, so
`SNAP_DAY` is now `null` and the card reads **"Final day - 30 Sep"** instead of
claiming a date is still counting. Setting `SNAP_DAY` back to a date restores the
live-refresh behaviour unchanged.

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
