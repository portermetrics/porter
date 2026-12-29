---
name: facebook-ads-campaign-performance-review
description: "Explain why Facebook Ads performance changed between two periods and prioritize next actions."
---

# Facebook Ads campaign performance review

## Scope
Explain why Facebook Ads performance changed between two periods and prioritize next actions. Use the connected Porter Metrics Facebook Ads account. Confirm the account ID first. The same account can be listed once per company, with the same data: any connected one works. Check which tools and fields are available. If a required capability is missing, identify it and stop the affected step. Never invent data.

## Inputs and checks
Confirm the primary result and compare equal complete periods with matching attribution, timezone and currency. Fetch campaign spend, impressions, clicks, results and value. Identify campaigns entering or leaving delivery.

## Data
`query_data` with `spend`, `impressions`, `cpm`, `inline_link_click_ctr`, `cost_per_inline_link_click` and the result metric by `campaign_name` and `campaign_id`, once per period. When a campaign explains the change, repeat for that campaign by `adset_name`, then by `ad_name`.

## Procedure
Rank campaigns by contribution to the absolute change in results or value. Check CPM, link CTR and click-to-result rate where comparable. Investigate the largest changes by ad set, ad and placement. Distinguish changes in spend mix from changes in efficiency.

## Output
Return a before-and-after scorecard, the three largest drivers and one test per driver. Label observations separately from possible explanations. Use reporting for a simple snapshot.

## Permissions
Read only. Do not change ads, budgets, targeting or delivery.
