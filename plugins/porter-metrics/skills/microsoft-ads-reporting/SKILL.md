---
name: microsoft-ads-reporting
description: Answer questions about Microsoft Advertising (Bing Ads) performance - spend, clicks, conversions, CPA, ROAS, search terms, Quality Score and impression share, by campaign, ad group, keyword or date. Use when the user asks for Microsoft Ads results, a report, a comparison between periods or a figure from Microsoft Ads.
---

# Microsoft Ads reporting

1. Find the account: `list_accounts(connector="microsoft-ads", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="microsoft-ads"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `microsoft_ads_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| spend | `Spend` - with `CurrencyCode` |
| clicks, impressions | `Clicks` - with `Impressions` |
| conversions | `Conversions` - with `CostPerConversion` |
| ROAS | `ReturnOnAdSpend` |
| campaign, ad group | `CampaignName` - `AdGroupName` for ad groups |
| what people typed | `SearchQuery` |
| share of impressions | `ImpressionSharePercent` |

## Read them right

- Field names use capitals, as Microsoft writes them.
- Volumes are smaller than on Google: use longer periods before judging a keyword.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.
