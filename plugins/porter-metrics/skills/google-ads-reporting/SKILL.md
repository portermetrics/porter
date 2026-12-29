---
name: google-ads-reporting
description: Answer questions about Google Ads performance - cost, clicks, conversions, CPA, ROAS, impression share and Quality Score, by campaign, ad group, keyword, device or date. Use when the user asks for Google Ads results, a report, a comparison between periods or a figure from Google Ads.
---

# Google Ads reporting

1. Find the account: `list_accounts(connector="google-ads", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="google-ads"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `google_ads_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| spend, cost | `cost_micros` - already in the account currency: do not divide by a million |
| conversions | `conversions` - `all_conversions` also counts secondary actions: say which one you used |
| cost per conversion, CPA | `cost_per_conversion` |
| ROAS | `conversion_value_per_cost` - for a total of several rows, sum `conversions_value` and divide it by the sum of `cost_micros` |
| why ads do not show more | `search_impression_share` - with `search_budget_lost_impression_share` and `search_rank_lost_impression_share` |
| what people typed | `search_term` - not the same as `keyword_info_text`, the keyword you bid on |
| campaign, ad group | `campaign_name` - `ad_group_name` for ad groups |

## Read them right

- If the answer says the fields cannot be combined, split them into two queries. Retrying the same list never works.
- With `cost_micros` in the query, campaigns without spend are left out. Use `impressions` when they matter.
- Separate branded searches before judging: they convert because the person had already decided.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/field-index.md`: field index
- `references/field-combinations.md`: field combinations
- `references/query-footguns.md`: query footguns
- `references/conversions-and-roas.md`: conversions and roas
- `references/specialized-reports.md`: specialized reports
- `references/shopping-product-reporting.md`: shopping product reporting
- `references/campaign-types.md`: campaign types
- `references/metric-relationships.md`: metric relationships
- `references/impression-share-primer.md`: impression share primer
- `references/time-trend.md`: time trend
- `references/device-segmentation.md`: device segmentation
- `references/geography-segmentation.md`: geography segmentation
- `references/demographics-segmentation.md`: demographics segmentation
- `references/campaign-segmentation.md`: campaign segmentation
