# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4–30 Sep; 4 Sep is the first day with delivery).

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

Frozen **5 Dec 2026, 8:20 am IST**, covering **4–30 Sep** — the whole of
September's delivery. **September is closed and every day in it is settled**, so
for the first time this report excludes nothing: there is no live part-day, and
`SNAP_DAY` is empty.
Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
437 calls placed · 105 lasted 20s · 47 lasted 60s. ₹51.46 per call placed and
**₹214.17 per call that actually held 20 seconds**.

**The account has spent nothing since 24 October 2026.** That is outside this
report's September scope, but it is the first thing a reader will ask about:
October took ₹18,476.76 across 21 days and then stopped, and there is no
delivery at all in November or December. Only *Pain Management* still reads
ACTIVE at Meta; everything else is PAUSED. If the client expects the ads to be
running, that is the conversation to have — not anything in the numbers below.

**What the two new days did to the headline.** The previous cut stopped at the
28th and held the 29th out as a part-day. Adding the settled 29th and 30th moved
both rates up:

| | 4–22 | 4–23 | 4–24 | 4–26 | 4–27 | 4–28 | **4–30** |
|---|---|---|---|---|---|---|---|
| Cost per call placed | ₹50.37 | ₹51.03 | ₹49.39 | ₹52.12 | ₹51.28 | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹51.55 | ₹53.24 | ₹52.64 | ₹56.01 | ₹55.52 | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹186.55 | ₹184.36 | ₹181.34 | ₹209.78 | ₹204.56 | ₹203.83 | **₹214.17** |
| …excluding Lipoma | ₹187.72 | ₹191.08 | ₹194.87 | ₹226.53 | ₹217.69 | ₹213.69 | **₹226.13** |

The 29th and 30th added 38 calls on ₹2,100.72 of call spend — ₹55.28 each,
dearer than the month to date, which is what lifted the headline from ₹51.08 to
₹51.46. Only 5 of those 38 held twenty seconds. Across every refresh recorded
here the per-call rate has stayed inside ₹49–₹53; read it as flat. Lipoma is
still holding the average down on its own — excluding it the account sits at
₹56.70 a call. Keep both rows in front of the client. Per-call figures cover
**call campaigns only**: NRI Elder Care drives website traffic and the NRI +
Bengaluru campaign optimised for WhatsApp conversations, so both sit outside
every per-call figure.

**Meta also revised 4–28 Sep up by ₹4.53** after the last publication
(₹28,994.36 → ₹28,998.89). No call counts moved.

**Final per-campaign closes for September** (call campaigns, ex-GST):

| Campaign | spend | calls | each | 20s | 60s |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | 32 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | 6 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | 4 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | 4 |
| Kukatpally (one-day test) | ₹502.22 | 5 | ₹100.44 | 1 | 1 |

**Lipoma closes as the cheapest line on the account by a wide margin** —
₹34.25 a call against ₹56.70 for everything else — and it did that on 102
calls, not a handful. It is the one campaign worth restarting first.
**Pain Management was the dearest of the four real call campaigns** at ₹58.11,
but it holds callers best: 61 of its 222 calls (27%) ran past twenty seconds and
32 (14%) past sixty, both the highest share on the account.

**WhatsApp stays paused** at ₹5,924.79 for **27 conversations**, ₹219.44 each.
Meta reports how far each went: 27 first replies, 13 conversations past one
message, 5 past three, and 29 total messaging connections. (The earlier cut also
reported 3 past five; this pull returns no
`messaging_user_depth_5_message_send` key at all, so that figure is simply not
available now rather than changed.) None of this is on the page: the `DAILY` row
format has no field for messaging depth.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day,
122 impressions, both campaigns still ACTIVE. Kept here because nobody has
explained it yet; delivery was normal afterwards until the account went quiet in
late October.

**Reconciliation for this refresh.** Campaign sums equal the account's own
`level: "ad_account"` daily totals on **both spend and impressions for all 26
delivery days**, and in total (₹31,099.61 / 414,595 impressions). Every 20s and
60s derivation divided to a whole number, per campaign per day and per campaign
for the period.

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
