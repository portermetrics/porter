---
name: facebook-ads-wasted-spend-audit
description: "Find Facebook Ads spend without results or above a target cost per acquisition."
---

# Facebook Ads wasted spend audit

## Scope
Find Facebook Ads spend without results or above a target cost per acquisition. Use the connected Porter Metrics Facebook Ads account. Confirm the account ID first. The same account can be listed once per company, with the same data: any connected one works. Check which tools and fields are available. If a required capability is missing, identify it and stop the affected step. Never invent data.

## Inputs and checks
Confirm conversion event, target CPA, attribution window and period. Fetch spend, clicks, results and conversion value by ad set or ad. Identify incomplete tracking and conversions still within the reporting delay.

## Data
`query_data` with `spend`, `inline_link_clicks`, the result metric (`purchase`, `lead` or the one the user names) and its cost (`cost_per_purchase`), by `campaign_name`, `adset_name` and `adset_id`. One read at ad set level is enough: add rows up for the campaign totals.

## Procedure
Separate zero confirmed results, missing results and results above target CPA. Compare spend with the target cost of one acquisition. Without a target, rank by spend and avoid declaring a loss. Avoid counting the same spend at multiple levels.

## Output
Show amount at risk by object, event count, CPA, evidence and proposed next check. Never label all flagged spend as recoverable savings or pause ads automatically.

## Permissions
Read only. Do not change ads, budgets, targeting or delivery.
