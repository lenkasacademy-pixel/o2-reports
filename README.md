# O2 Health Hub — Meta Ads calls report

Client-facing report for **O2 Health Hub** (Meta ad account `924502380456661`).

Live: https://lenkasacademy-pixel.github.io/o2-reports/

A single self-contained `index.html`. Figures are baked into the `CAMPS` and
`DAILY` arrays near the bottom of the file — nothing calls the network.

**Scope: September 2026 only** (4–30 Sep; 4 Sep is the first day with delivery).
The month is closed, so the scope is final and nothing more will be added to it.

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

Frozen **4 Dec 2026, 8:25 am IST**. **September 2026 is now closed and every day on this
page is settled** — 4–30 September, 26 delivering days (nothing served on 7 Sep).
There is no part-day any more, so `SNAP_DAY` is `null` and nothing is excluded from the
headlines; the "Yesterday" card renames itself *Last day of the month*.

Ad spend ₹31,099.61 + 18% GST ₹5,597.93 = **₹36,697.54 billed**.
**437 calls placed** · 105 lasted 20s · 47 lasted 60s. **₹51.46 per call placed**,
**₹214.17 per call that held 20 seconds** and ₹478.47 per minute-long call.

### What changed from the 29 Sep cut (4–28 Sep)

| | 4–28 Sep (published) | 4–30 Sep (final) |
|---|---|---|
| Ad spend | ₹28,994.36 | **₹31,099.61** |
| Calls placed | 399 | **437** |
| Cost per call placed | ₹51.08 | **₹51.46** |
| …excluding Lipoma | ₹55.25 | **₹56.70** |
| Cost per 20-second call | ₹203.83 | **₹214.17** |

Two more days of delivery (29th and 30th) added ₹2,100.72 and 38 calls but only 5 more
20-second calls, which is why the 20-second rate moved more than the per-call rate. Across
every refresh recorded here the per-call rate has stayed inside ₹49–₹53; read it as flat.

**Meta revised 28 September after it was published**, by ₹3.53 in total (Autism
₹494.70 → ₹495.44, Pain Management ₹694.21 → ₹694.98, Lipoma ₹370.06 → ₹373.08); no call
counts moved. The 29th, published as a ₹71.22 part-day, closed at **₹1,056.20**. That is
the whole case for keeping a part-day out of the headlines.

### Final per-campaign closes

| Campaign | Spend | Calls | Each | 20s+ | Per 20s call |
|---|---|---|---|---|---|
| Pain Management | ₹12,900.47 | 222 | ₹58.11 | 61 | ₹211.48 |
| Lipoma Removal | ₹3,493.24 | 102 | **₹34.25** | 21 | ₹166.34 |
| Endoscopy | ₹3,460.95 | 66 | ₹52.44 | 12 | ₹288.41 |
| Autism | ₹2,131.13 | 42 | ₹50.74 | 10 | ₹213.11 |
| Kukatpally (one-day test) | ₹502.22 | 5 | ₹100.44 | 1 | ₹502.22 |

**Only Pain Management is still ACTIVE at Meta**, so `LIVE` is now `new Set([4])` — Lipoma
was paused after the month closed and no longer carries the live tag.

**Lipoma ended as the cheapest line per call placed and the cheapest per 20-second call.**
It took ₹3,493.24 for 102 calls at ₹34.25, against ₹56.70 for everything else. Keep both
rows in front of the client: Lipoma holds the whole account average down on its own.

**Pain Management has the largest share of calls that last** — 61 of its 222 (27%) held
twenty seconds and 32 (14%) held a minute, its ₹403.14 per minute-long call the best on the
account. Endoscopy is the opposite: 66 calls at a fair ₹52.44, but only 12 held twenty
seconds, **₹288.41 per real conversation**.

Per-call figures cover **call campaigns only**: NRI Elder Care drives website traffic
(₹2,686.81, result indicator `offsite_conversion.fb_pixel_custom.HEnquiry`, which Meta
reports as "Not available") and the NRI + Bengaluru campaign optimised for WhatsApp
conversations, so both sit outside every per-call figure.

**WhatsApp closed** at ₹5,924.79 for **27 conversations**, ₹219.44 each. Meta also reports
how far each went: 27 first replies, 13 conversations past one message, 5 past three — and
every one of the deep ones is the Gulf ad set. None of that is on the page; the `DAILY` row
format has no field for messaging depth.

**6 September is a zero-spend day carrying 2 calls** (delayed attribution). Meta returns no
day row for it at all — no spend, no impressions — so it has to be kept by hand, or the
Autism day rows sum to 40 calls against Meta's own total of 42. Its durations are not
derivable and are recorded as 0, which means unknown, not a real zero.

**18 September was a near-total stop** — the whole account spent ₹6.43 that day, 122
impressions, with campaigns still ACTIVE. Kept here because nobody has explained it yet;
delivery was normal either side of it and for the rest of the month.

## GST and dates

`GST = 0.18` — Meta bills 18% GST on ad spend in India. The headline "Total billed"
is GST-inclusive; **every per-call cost is ex-GST**, so it reconciles against Ads
Manager, and each one is labelled that way on the page.

`SNAP_DAY` is the part-day and `YDAY` the last complete day, which is what the Yesterday
card reads. Both are plain constants — move them together on every refresh, or the card
will silently show a stale day. **Now that September is closed there is no part-day:
`SNAP_DAY` is `null`, which keeps every row in the totals, and `YDAY` is the last day in
scope.** The card's own wording switches on `SNAP_DAY`, so do not hand-write either label.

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
- Recent days keep settling for ~48h; re-pull the whole month rather than appending. This
  is not optional: 28 Sep moved by ₹3.53 and 29 Sep went from ₹71.22 to ₹1,056.20 between
  the two refreshes.
- A campaign-level pull with `time_increment` returns **no row at all** for a day with no
  spend and no impressions, even when the campaign total credits calls to that day. Check
  each campaign's day rows against its period total on calls, not only on spend, or a day
  like 6 Sep disappears silently.
- Filter the campaign listing on `effective_status IN [..., "ARCHIVED", "DELETED"]`.
  `O2 Guardian | NRI Elder Care | CTWA | v1` is ARCHIVED on this account; it has never
  spent, so it stays out of `CAMPS`, but you only know that by asking for it.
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
