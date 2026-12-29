---
name: linkedin-pages-reporting
description: Answer questions about organic LinkedIn company Pages - impressions, engagement, clicks, followers and page views, by post, audience or month. Use when the user asks for LinkedIn Pages results, a report, a comparison between periods or a figure from LinkedIn Pages.
---

# LinkedIn Pages reporting

1. Find the account: `list_accounts(connector="linkedin-pages", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="linkedin-pages"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period.

## Pick the fields

Names work with or without the `linkedin_pages_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| impressions | `impressions` |
| engagement | `engagements` - with `reactions`, `comments` and `shares` |
| new followers | `newFollowers` - `totalFollowers` is the figure of today |
| page views | `pageViews` |
| text and link of the post | `postText` - with `postUrl` |
| who follows | `industry` - also `seniority` and `jobFunction` |

## Read them right

- One post field turns the whole query into post data and lowers the Page totals. Ask for Page totals and posts in separate queries.
- Post figures are totals since the post was published: rank posts, never add them into a month.
- Recompute the engagement rate from totals when a row covers several days.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/pages-query-planning.md`: pages query planning
