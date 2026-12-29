---
name: facebook-ads-roas-analysis
description: "Calculate purchase ROAS and diagnose changes in attributed revenue for Facebook and Instagram ads."
---

# Facebook Ads ROAS analysis

## Scope
Calculate purchase ROAS and diagnose changes in attributed revenue for Facebook and Instagram ads. Use the connected Porter Metrics Facebook Ads account. Confirm the account ID first. The same account can be listed once per company, with the same data: any connected one works. Check which tools and fields are available. If a required capability is missing, identify it and stop the affected step. Never invent data.

## Inputs and checks
Confirm purchase event, value field, attribution window, currency and date range. Fetch purchase value, purchases and spend by campaign. Keep data from different currencies or attribution settings separate.

## Data
`query_data` with `spend`, `purchase`, `value_omni_purchase` (purchase value) and `purchase_roas_purchase` by `campaign_name`. Keep one attribution window in every read and name it. `purchase_roas_purchase` is the figure Ads Manager shows by default.

## Procedure
Compute ROAS as total attributed purchase value / total spend. Use cost per purchase and average purchase value to explain changes. Show zero spend as undefined and missing values as unknown. Do not treat Meta-attributed value as incremental revenue or profit.

## Output
Return portfolio and campaign ROAS, spend, purchase value and purchase count. Compare with a user-supplied target when available and show which campaigns contribute most to the change.

## Permissions
Read only. Do not change ads, budgets, targeting or delivery.
