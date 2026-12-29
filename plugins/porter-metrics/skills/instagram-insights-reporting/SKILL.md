---
name: instagram-insights-reporting
description: Answer questions about organic Instagram - reach, engagement, likes, comments, saves, followers, reels and stories, by post, format or date. Use when the user asks for Instagram Insights results, a report, a comparison between periods or a figure from Instagram Insights.
---

# Instagram Insights reporting

1. Find the account: `list_accounts(connector="instagram-insights", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="instagram-insights"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period.

## Pick the fields

Names work with or without the `instagram_insights_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| reach of a post | `post_reach` - `reach` is the reach of the account |
| likes, comments, saves | `like_count` - with `comments_count` and `saved` |
| engagement of a post | `post_engagement_rate` |
| reel plays | `reels_plays` - with `reels_total_interactions` |
| format | `media_type` - `media_product_type` separates reels from feed |
| text and link of the post | `caption` - with `permalink` |
| followers | `followers_count` - account figure of today |

## Read them right

- Without a range the answer covers the last 30 days only. If the account posts little, pass a wider range.
- Never mix account figures with post figures in one query: the account figure repeats on every row.
- Add `id` and `timestamp` to get one row per post. With the date alone, posts of the same day are merged.
- This connector covers accounts the user manages, not competitors.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/query-planning.md`: query planning
