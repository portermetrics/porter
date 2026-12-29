---
name: google-analytics-4-reporting
description: Answer questions about website traffic in Google Analytics 4 - users, sessions, engagement, key events, conversions and revenue, by channel, source, landing page, country, device or date. Use when the user asks for Google Analytics 4 results, a report, a comparison between periods or a figure from Google Analytics 4.
---

# Google Analytics 4 reporting

1. Find the account: `list_accounts(connector="google-analytics-4", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="google-analytics-4"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `google_analytics_4_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| users, as shown in GA4 | `activeUsers` - `totalUsers` runs a little higher |
| sessions | `sessions` |
| channel | `sessionDefaultChannelGroup` |
| source and medium | `sessionSourceMedium` |
| landing page | `landingPagePlusQueryString` |
| key events, conversions | `keyEvents` |
| engagement | `engagementRate` |
| revenue | `purchaseRevenue` - `totalRevenue` adds ads and subscriptions |

## Read them right

- Users are distinct people: never add daily or page rows. For a weekly or monthly table, run one query per period without a date dimension.
- Page views and events do add up. Ratios never do: divide the totals again.
- The most recent day or two may still change in GA4.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/analytics-4-query-planning.md`: analytics 4 query planning
