---
name: google-search-console-reporting
description: Answer questions about organic search in Google Search Console - clicks, impressions, CTR and average position, by query, page, country, device or date. Use when the user asks for Google Search Console results, a report, a comparison between periods or a figure from Google Search Console.
---

# Google Search Console reporting

1. Find the account: `list_accounts(connector="google-search-console", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="google-search-console"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period.

## Pick the fields

Names work with or without the `google_search_console_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| clicks from Google | `clicks` |
| times shown | `impressions` |
| click rate | `ctr` - recompute it as clicks / impressions when you group rows |
| ranking | `position` - average: lower is better |
| search, keyword | `query` |
| page | `page` |
| rich results | `search_appearance` |

## Read them right

- Google hides rare queries, so the rows by query add up to less than the total. Take totals without the `query` dimension.
- The last two or three days are incomplete. End the comparison before them.
- Clicks here and sessions in Analytics measure different things and will not match.
- Search Console cannot be joined with another connector in one query: run two and match them by date.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/search-console-query-planning.md`: search console query planning
