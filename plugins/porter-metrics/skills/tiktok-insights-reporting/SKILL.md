---
name: tiktok-insights-reporting
description: Answer questions about organic TikTok - video views, likes, shares, comments, followers, profile views and audience, by video or date. Use when the user asks for TikTok Insights results, a report, a comparison between periods or a figure from TikTok Insights.
---

# TikTok Insights reporting

1. Find the account: `list_accounts(connector="tiktok-insights", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="tiktok-insights"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period.

## Pick the fields

Names work with or without the `tiktok_insights_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| views of a video | `video_views` |
| likes, comments, shares | `video_likes` - with `video_comments` and `video_shares` |
| people reached | `video_reach` |
| text and link of the video | `video_caption` - with `video_share_url` |
| followers | `followers_count` - account figure of today |
| new followers per day | `daily_new_followers` |
| profile visits | `profile_views` |

## Read them right

- Video figures are totals since the video was published, not what it earned inside the range.
- Never mix account figures with video figures in one query.
- This covers organic videos. Ad results are in TikTok Ads.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account; that is the user's step, and saved reports keep working.

## More detail

- `references/organic-insights.md`: organic insights
