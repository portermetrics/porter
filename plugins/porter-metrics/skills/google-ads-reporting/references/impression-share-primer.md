# Impression share — reading "why aren't we showing?"

## Ad Rank is not a field

Every search triggers a split-second auction. **Ad Rank** decides whether the ad
shows, where, and what it costs:

> bid × Quality (ad relevance + expected CTR + landing-page experience) ×
> context (device, location, time, query) × expected impact of assets

It is recomputed for **every single search** and then discarded, so neither the
Google Ads API nor Porter has an Ad Rank field. You measure its **consequence**:
how often you failed to show, and why.

## The two families — do not mix them

| Concept | Overall (the default) | Top of page | Absolute top |
|---|---|---|---|
| Got it | `search_impression_share` | `search_top_impression_share` | `search_absolute_top_impression_share` |
| Missed → budget | `search_budget_lost_impression_share` | `search_budget_lost_top_impression_share` | `search_budget_lost_absolute_top_impression_share` |
| Missed → rank | `search_rank_lost_impression_share` | `search_rank_lost_top_impression_share` | `search_rank_lost_absolute_top_impression_share` |

Use the **overall** trio for "are we missing reach, and why?" — it is the
canonical Search IS / Search Lost IS from the Google Ads UI. Report the `_top_`
and `_absolute_top_` families only when the question is specifically about
winning premium positions, and say that is what you are answering.

Within a family, `IS + budget_lost + rank_lost ≈ 100%` of eligible reach, which
is what splits your missed impressions into **money** and **quality/bid**.

## The diagnosis

| What you see | What it is | The fix |
|---|---|---|
| High rank-lost, low budget-lost | Quality or bid problem | Improve Quality Score (relevance, expected CTR, landing) and/or raise the bid — **NOT** the budget |
| High budget-lost, low rank-lost | Money problem | Raise the daily budget — this is proven demand you cannot afford |
| Both high | Mixed | Fix rank first, because it makes clicks cheaper; then feed budget |

**Hard rule: rank-lost impression share never justifies a budget raise.**

## The call

`google_ads_analysis.impression_share` builds the impression-weighted weekly
series per campaign, classifies the trajectory (Winning, New, Healthy, Volatile,
Losing, Crashing, Crashed) and tags the driver of any decline, ranked by the
spend at stake.

## Caveats

- **`0.0999` and `0.9001` are not numbers — they are Google's censoring.** The
  API never reports a share below 10% or above 90%: it returns exactly `0.0999`
  for *"< 10%"* and `0.9001` for *"> 90%"*. So several campaigns with wildly
  different spend and impressions legitimately come back with the **identical**
  `0.0999`, and that is not a Porter bug, a cache or a broken join. Porter passes
  the value through untouched. Read them as bounds and say so — *"below 10%"*,
  never *"9.99%"* — and never compare two campaigns that both sit at a sentinel.
- **Search only.** These fields read ~0 on Display, Demand Gen and Video, which
  have no Search auction. Do not report them there.
- **Auction Insights — the comparison against competitors — is not available.**
  The catalog publishes `google_ads_auction_insight_*` fields, but Porter stores
  no table behind them, so every query using one fails. There is no
  competitor-domain dimension either. Impression share **of your own account** is
  what this skill covers and it does have data; overlap rate, outranking share and
  position above rate do not. Say that plainly instead of retrying.
- They are **modelled estimates**, not exact counts.
- The **numeric** Quality Score is unreliable at keyword grain in this connector —
  it sums across ad groups and can exceed 10. Grade on the three categorical
  pillars instead; see `quality-score` in the google-ads-audit skill.
