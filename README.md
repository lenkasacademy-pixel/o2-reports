# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4-30 Sep; 4 Sep was the first day with delivery).
The month is **complete and fully settled** — every figure on the page is final.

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

Frozen **14 Dec 2026, 8:00 am IST**, covering **4-30 Sep — September is closed and
every day in it is settled**. There is no part-day left to exclude, so `SNAP_DAY`
is now the empty string and all 27 delivery days count toward the headline.
Ad spend Rs 31,099.61 + 18% GST Rs 5,597.93 = **Rs 36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. Rs 51.46 per call placed and
**Rs 214.17 per call that actually held 20 seconds**.

**The month ended on two dear days, and the whole account is now one campaign.**
The 29th settled at Rs 1,056.20 for 20 calls (Rs 52.81) and the 30th at Rs 1,044.52
for 18 calls (Rs 58.03) — both above the month's Rs 51.46 average, and both for the
same reason: Pain Management got expensive while Lipoma did not.

| | 29 Sep | 30 Sep |
|---|---|---|
| Pain Management | Rs 669.68 · 9 calls · Rs 74.41 | Rs 587.29 · 5 calls · **Rs 117.46** |
| Lipoma | Rs 386.52 · 11 calls · Rs 35.14 | Rs 457.23 · 13 calls · Rs 35.17 |

**Pain Management's last day is the worst day it ever had** — Rs 117.46 a call, on
5 calls and no 20-second connect at all. One day is not a trend, but it is the
reason both headline rates rose over the final 48 hours, and it is the only
campaign still ACTIVE at Meta.

**Lipoma has paused.** It was still ACTIVE at the last refresh; Meta now reports it
PAUSED, so `LIVE` has gone from `{4, 6}` to `{4}`. It closes as **the cheapest line
on the account by a wide margin**: Rs 3,493.24 for **102 calls at Rs 34.25**, against
Rs 56.70 for everything else. Its daily rate never left the Rs 33-45 band across all
nine days. It is also the only line whose cost per call did not drift upward as the
month ended.

**Autism and Endoscopy both closed on schedule.** Autism's last day was the 28th
(Rs 495.44, 12 calls, Rs 41.29) and it ends at Rs 2,131.13 for 42 calls, Rs 50.74 each.
Endoscopy's last day was the 27th and it ends at Rs 3,460.95 for 66 calls (Rs 52.44),
of which only 12 held twenty seconds — **Rs 288.41 per real conversation**, the dearest
of the call campaigns bar the one-day Kukatpally test.

**Revisions since the 29 Sep snapshot.** Meta settled 28 Sep up by Rs 4.53 in total
(Lipoma +Rs 3.02, Pain +Rs 0.77, Autism +Rs 0.74) with no call counts moving; impressions
and reach moved a few dozen on the same three rows. The published 4-28 cost per call
of Rs 51.08 recomputes to Rs 51.10 on the settled figures — the revision is immaterial.
The 29th, published as a Rs 71.22 part-day, settled at Rs 1,056.20.

**WhatsApp stays paused** at Rs 5,924.79 for **27 conversations**, Rs 219.44 each —
unchanged, and re-pulled this refresh to confirm it. Meta also reports how far each
went: 27 first replies, 13 conversations past one message, 5 past three. None of that
is on the page; the `DAILY` row format has no field for messaging depth. Note the
campaign booked a 27th conversation on **24 Sep against zero spend and zero
impressions** — that row is deliberately not in `DAILY` (it would add a day column
carrying nothing a reader can use), which is why the page's day table stops the
WhatsApp line at the 22nd.

**Read the headline carefully — Lipoma is still holding the average down on its own:**

| | 4-22 | 4-24 | 4-26 | 4-27 | 4-28 | 4-29 | 4-30 |
|---|---|---|---|---|---|---|---|
| Cost per call placed | Rs 50.37 | Rs 49.39 | Rs 52.12 | Rs 51.28 | Rs 51.10 | Rs 51.18 | **Rs 51.46** |
| …excluding Lipoma | Rs 51.55 | Rs 52.64 | Rs 56.01 | Rs 55.52 | Rs 55.26 | Rs 55.78 | **Rs 56.70** |
| Cost per 20-second call | Rs 186.55 | Rs 181.34 | Rs 209.78 | Rs 204.56 | Rs 203.87 | Rs 208.19 | **Rs 214.17** |
| …excluding Lipoma | Rs 187.72 | Rs 194.87 | Rs 226.53 | Rs 217.69 | Rs 213.71 | Rs 219.14 | **Rs 226.13** |

Across every cut recorded here the per-call rate has stayed inside Rs 49-53, and the
final month figure of Rs 51.46 sits in the middle of that band — read it as flat.
Excluding Lipoma the account closes at Rs 56.70 a call. Keep both rows in front of
the client. Per-call figures cover **call campaigns only**: NRI Elder Care drives
website traffic and the NRI + Bengaluru campaign optimised for WhatsApp
conversations, so both sit outside every per-call figure.

**18 September was a near-total stop** — the whole account spent Rs 6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal for the rest of the month.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` names a part-day to hold out of every total, and `YDAY` the day the
breakout card reads. Both are plain constants — move them together on every refresh,
or the card will silently show a stale day. **September is closed, so `SNAP_DAY` is
now `""`**: nothing is held out and `YDAY` is 30 Sep, the last day of the month. The
card relabels itself "Final day" rather than "Yesterday" when `SNAP_DAY` is empty, and
the part-day machinery comes back on its own the moment a real part-day is named again.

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
  It became a set on 23 Sep when Lipoma started and WhatsApp was paused, and it
  narrowed to `{4}` on the 14 Dec refresh when Meta reported Lipoma PAUSED. Keep it
  in step with the statuses or the "live" tag lies.
- Update the snapshot date in `index.html` (title comment, masthead stamp, footer)
  and here.
- The `msg` campaign has **no column for messaging conversations** — `DAILY`'s
  `placed` is phone calls only, and the page renders msg rows as "no calls —
  WhatsApp". Conversation counts live in this README alone, so re-pull them
  (`results`, indicator `onsite_conversion.messaging_conversation_started_7d`)
  whenever you touch the WhatsApp paragraph above.
