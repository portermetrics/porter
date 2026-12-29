---
name: facebook-insights-reporting
description: Answer questions about organic Facebook Pages - reach, impressions, engagement, reactions, followers and video views, by post, type or date. Use when the user asks for Facebook Insights results, a report, a comparison between periods or a figure from Facebook Insights.
---

# Facebook Insights reporting

1. Find the account: `list_accounts(connector="facebook-insights", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="facebook-insights"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period.

## Pick the fields

Names work with or without the `facebook_insights_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| followers | `follows` |
| people reached by the Page | `page_impressions_unique` - see the windows below |
| people reached by a post | `post_impressions_unique` |
| clicks on posts | `post_clicks` |
| engagement of a post | `post_engagement_rate` |
| text and link of the post | `post_message` - with `post_link` |
| type of post | `post_type_string` |

## Read them right

- Unique reach only exists over 1, 7 or 28 days. Porter returns the closest window: name it, and never ask for unique reach over more than 31 days without a date dimension.
- Never add daily unique reach: the same person counts every day.
- Meta Business Suite may show a different window for the same month.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/unique-and-reach-periods.md`: unique and reach periods
