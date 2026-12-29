---
name: facebook-ads-creative-fatigue
description: "Find Facebook or Instagram ads whose response is declining as exposure increases."
---

# Facebook Ads creative fatigue

## Scope
Find Facebook or Instagram ads whose response is declining as exposure increases. Use the connected Porter Metrics Facebook Ads account. Confirm the account ID first. The same account can be listed once per company, with the same data: any connected one works. Check which tools and fields are available. If a required capability is missing, identify it and stop the affected step. Never invent data.

## Inputs and checks
Compare the last two complete seven-day periods by ad and placement. Pull spend, reach, impressions, link clicks and results. Use comparable audiences and note creative or budget changes.

## Data
`query_data` with `spend`, `impressions`, `reach`, `frequency`, `inline_link_click_ctr` and `cost_per_inline_link_click` by `ad_name` and `ad_id`, once per period, without a date dimension. An ad with fewer than 1,000 impressions in either period is a small sample.

## Procedure
Calculate frequency from impressions / reach for each period and link CTR from link clicks / impressions. Flag rising frequency with falling CTR. Check whether cost per result also rose. Separate small samples and new ads. Treat fatigue as a hypothesis.

## Output
Rank candidates by current spend with before and after values. Suggest one creative variation and a success metric per candidate. Use ad-creative-test-plan for a controlled follow-up.

## Permissions
Read only. Do not change ads, budgets, targeting or delivery.
