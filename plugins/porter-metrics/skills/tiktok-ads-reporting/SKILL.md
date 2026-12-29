---
name: tiktok-ads-reporting
description: Answer questions about TikTok ads performance - spend, conversions, cost per conversion, CTR, CPM and video retention, by campaign, ad group, ad or date. Use when the user asks for TikTok Ads results, a report, a comparison between periods or a figure from TikTok Ads.
---

# TikTok Ads reporting

1. Find the account: `list_accounts(connector="tiktok-ads", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="tiktok-ads"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `tiktok_ads_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| spend | `spend` |
| conversions | `conversion` - with `cost_per_conversion` |
| clicks, impressions | `clicks` - with `impressions` |
| CTR | `ctr` - a fraction: 0.0047 is 0.47 % |
| purchases | `complete_payment` - with `complete_payment_roas` |
| hook and retention | `video_watched_2s` - with `video_watched_6s`, `video_views_p50` and `video_views_p100` |
| campaign, ad group, ad | `campaign_name` - `adgroup_name`, `ad_name` |

## Read them right

- When a row joins several campaigns, recompute CTR, CPC and CPM from spend, clicks and impressions.
- An account that spends and shows zero rows may be running GMV Max: it has its own report.
- Conversions are the ones of the goal of each ad group: two campaigns may count different things.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account; that is the user's step, and saved reports keep working.

## More detail

- `references/performance-reporting.md`: performance reporting
- `references/gmv-max-reporting.md`: gmv max reporting
