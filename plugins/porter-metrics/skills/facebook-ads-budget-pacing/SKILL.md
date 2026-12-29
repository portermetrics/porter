---
name: facebook-ads-budget-pacing
description: "Check whether Facebook Ads spend is on track against a monthly or flight budget and propose reallocations."
---

# Facebook Ads budget pacing

## Scope
Check whether Facebook Ads spend is on track against a monthly or flight budget and propose reallocations. Use the connected Porter Metrics Facebook Ads account. Confirm the account ID first. The same account can be listed once per company, with the same data: any connected one works. Check which tools and fields are available. If a required capability is missing, identify it and stop the affected step. Never invent data.

## Inputs and checks
Confirm budget amount, currency, dates, scheduled active days and scope. Fetch actual spend through the last complete day. Identify campaign-level and ad-set-level limits without adding both together.

## Data
`query_data` with `spend` by `campaign_name` and `date` for the period so far. The configured limits come from `read_action` with `facebook_ads.campaign_list` and `facebook_ads.adset_list` (`daily_budget`, `lifetime_budget`), which Meta returns in minor units for currencies with cents: 5000 is 50.00 USD.

## Procedure
For even pacing compute expected spend as total budget × elapsed active days / total active days. Use a supplied schedule instead when available. Calculate remaining budget and divide by remaining active days for the required daily rate. Handle overspend or zero remaining days explicitly.

## Output
Return expected versus actual spend, variance, remaining funds and proposed daily amounts. Ensure allocations reconcile to the approved total. Route any approved edits through campaign-editing.

## Permissions
Read only. Do not change ads, budgets, targeting or delivery.
