# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; the 4th is the first day with delivery
and the month is now complete and settled).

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

Frozen **21 Dec 2026, 8:10 am IST**, covering the **whole month, 4-30 Sep**.
September closed long ago and every day in the data is now fully settled, so
`SNAP_DAY` is `null` and **nothing is excluded from the headlines** — the page
labels the 30th "Final day" rather than "Yesterday" and says the month is closed.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed - 105 lasted 20s - 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**The month ran two days longer than the last cut showed.** At the 29 Sep
snapshot the 29th was a part-day worth Rs 71.22 for 3 calls and the 30th did not
exist yet. They closed at **Rs 1,056.20 for 20 calls** and **Rs 1,044.52 for 18
calls** — Pain Management and Lipoma only, both days.

| | 4-28 (published) | 4-30 (now) |
|---|---|---|
| Ad spend | Rs 28,994.36 | **Rs 31,099.61** |
| Calls placed | 399 | **437** |
| Cost per call placed | Rs 51.08 | **Rs 51.46** |
| …excluding Lipoma | Rs 55.25 | **Rs 56.70** |
| Cost per 20-second call | Rs 203.83 | **Rs 214.17** |
| …excluding Lipoma | Rs 213.69 | **Rs 226.13** |
| Cost per 60-second call | Rs 443.10 | **Rs 478.47** |

**Both per-call rates moved against us on the last two days, and duration is why.**
The 29th and 30th bought 38 calls for Rs 2,100.72 — Rs 55.28 each, in line with the
month — but only **5 of those 38 held twenty seconds**, against 24% across the
month, and **just one ran a full minute**. That pulls cost per 20-second call from
Rs 203.83 to Rs 214.17 and cost per 60-second call from Rs 443.10 to Rs 478.47,
while cost per call placed barely moves. Two days of ordinary volume bought almost
no duration.

**Final per-campaign figures (all seven now closed or steady):**

| Campaign | Days | Spend | Calls | Each | 20s | Per 20s |
|---|---|---|---|---|---|---|
| Pain Management | 21 | Rs 12,900.47 | 222 | Rs 58.11 | 61 | Rs 211.48 |
| WhatsApp (msg) | 11 | Rs 5,924.79 | — | — | — | — |
| Lipoma Removal | 9 | Rs 3,493.24 | 102 | **Rs 34.25** | 21 | Rs 166.34 |
| Endoscopy | 5 | Rs 3,460.95 | 66 | Rs 52.44 | 12 | Rs 288.41 |
| NRI Elder Care (web) | 4 | Rs 2,686.81 | — | — | — | — |
| Autism | 6 | Rs 2,131.13 | 42 | Rs 50.74 | 10 | Rs 213.11 |
| Kukatpally (1-day test) | 1 | Rs 502.22 | 5 | Rs 100.44 | 1 | Rs 502.22 |

**Only Pain Management is still ACTIVE at Meta.** Lipoma is now PAUSED — it last
spent on 30 September. `LIVE` is down to `{4}`. Autism (last spend 28 Sep) and
Endoscopy (27 Sep) closed exactly where the previous cut left them.

**Lipoma stayed the cheapest line per call placed right to the end** — Rs 34.25
across 102 calls, against Rs 56.70 for everything else. Keep both rows in front of
the client: the account average flatters itself on Lipoma alone.

**Meta's final revisions were tiny.** Only 28 September moved after publication,
and only on spend: Autism +Rs 0.74, Pain +Rs 0.77, Lipoma +Rs 3.02 (Rs 4.53 in
total, with a few dozen impressions). **No call count on any settled day changed.**

**18 September was a near-total stop** — the whole account spent Rs 6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it; delivery was normal either side.

**WhatsApp closes at Rs 5,924.79 for 27 conversations**, Rs 219.44 each — unchanged
from the last cut, as it spent nothing after 22 Sep. Meta still reports the depth:
29 total messaging connections, 27 first replies, 13 conversations past one message,
5 past three. **The `messaging_user_depth_5_message_send` key is no longer returned
at all** (it gave 3 in September), so that line has been dropped rather than carried
forward. None of this is on the page: the `DAILY` row format has no field for
messaging depth.

Per-call figures cover **call campaigns only**: NRI Elder Care drives website
traffic and the NRI + Bengaluru campaign optimised for WhatsApp conversations, so
both sit outside every per-call figure.

**A new campaign appeared on the account but has never delivered** —
`O2 Guardian | NRI Elder Care | CTWA | v1` (`120251798076370695`), ARCHIVED, Rs 0
and zero impressions. It is deliberately left out of `CAMPS`; add it only if it
ever spends, appended to the end.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the last day present in the data **when that day is still a part-day**,
and `YDAY` the last complete day, which is what the day card reads. Both are plain
constants — move them together on every refresh, or the card will silently show a
stale day. **Set `SNAP_DAY` to `null` once every day in the window is settled**, as it
is now: a settled day must not be excluded from the headlines or labelled "so far".
The card titles itself "Yesterday" or "Final day" off that constant, so nothing else
needs changing.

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
  and the baked-figures comment) and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
