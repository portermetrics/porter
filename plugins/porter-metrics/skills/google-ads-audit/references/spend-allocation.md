# Spend allocation — raise, cut, fix first, or leave alone

**What you deliver:** a per-campaign verdict ordered by dollars, and the
reallocation move that follows from it.

## The signals

One campaign-grain pull: `google_ads_campaign_name`, `google_ads_cost_micros`,
`google_ads_conversions`, `google_ads_conversions_value`,
`google_ads_conversion_value_per_cost`,
`google_ads_search_budget_lost_impression_share`,
`google_ads_search_rank_lost_impression_share`. CPA is computed as cost ÷
conversions. Use the **overall** lost-IS fields, never the `_top_` variants —
see `impression-share-primer` in the google-ads-reporting skill.

## The 2×2

1. **Baseline** = the account-weighted ROAS and CPA across the **non-brand**
   campaigns being compared. Exclude the brand campaign: its 40×+ ROAS would
   flatter the bar everyone else is judged against. See
   `references/brand-vs-nonbrand.md`.
2. **Efficiency** vs that baseline → better or worse, at roughly a 1.3× gap, and
   volume-gated. Value tracked → judge on ROAS. Value ≈ 0 → judge on CPA; never
   ROAS-judge a campaign with no value.
3. **Budget cap** = `search_budget_lost_impression_share` high.

| | Budget-capped | Not capped |
|---|---|---|
| **Better than baseline** | 🟢 **Raise** — proven demand it cannot afford | ✅ **Fine** — already capturing its demand |
| **Worse than baseline** | **Fix first** — the cap is not the problem | 🔴 **Cut / reallocate** |

4. **Rank by dollars** — biggest spend first, and for raises, by the size of the
   lost impression share.

## The rule that gets broken most

If a campaign is losing impressions to **rank**, more budget does nothing. That
is a bid, Quality Score or relevance fix. Check `rank_lost` before recommending
any raise — a "raise" against rank-lost spends more on auctions you are still
losing.

## Output

Per campaign: identity (spend, conversions, value) · efficiency vs baseline with
the delta · the budget and rank signals · the verdict · a where·what·why
recommendation. Then the roll-up: top raises, top cuts, and the move from losers
to capped winners. Budget is set at **campaign** level; within a campaign the
lever is bids and targets, not budget.
