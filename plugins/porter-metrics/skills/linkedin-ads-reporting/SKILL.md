---
name: linkedin-ads-reporting
description: Answer questions about LinkedIn ads performance - spend, clicks, CTR, CPC, leads and conversions, by campaign, campaign group, creative, industry, seniority or date. Use when the user asks for LinkedIn Ads results, a report, a comparison between periods or a figure from LinkedIn Ads.
---

# LinkedIn Ads reporting

1. Find the account: `list_accounts(connector="linkedin-ads", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="linkedin-ads"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `linkedin_ads_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| spend | `costInLocalCurrency` |
| clicks, impressions | `clicks` - with `impressions` |
| CTR, CPC | `ctr` - a fraction. `cpc` is in the account currency |
| campaign | `campaignName` - `campaignGroupName` for groups |

## Read them right

- Ask for one level per query. With campaign and creative together you get creatives.
- Use one audience dimension per query, such as industry or seniority, and never with creatives.
- LinkedIn clicks cost more than on other networks: compare cost per qualified lead, not CPC.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/query-planning.md`: query planning
