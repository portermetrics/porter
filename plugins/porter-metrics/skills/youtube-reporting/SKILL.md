---
name: youtube-reporting
description: Answer questions about YouTube channels - views, watch time, retention, subscribers, traffic sources and audience, by video, country, device or date. Use when the user asks for YouTube results, a report, a comparison between periods or a figure from YouTube.
---

# YouTube reporting

1. Find the account: `list_accounts(connector="youtube", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="youtube"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period.

## Pick the fields

Names work with or without the `youtube_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| views | `views` - `engaged_views` leaves out the first seconds of Shorts |
| watch time | `estimated_minutes_watched` - minutes |
| retention | `average_view_percentage` - with `average_view_duration` |
| subscribers gained | `subscribers_gained` - subtract `subscribers_lost` for the net |
| video | `video_title` - with `video_url` and `video_published_at` |
| where viewers come from | `traffic_source_type` |
| Shorts or long videos | `content_type` |
| age and gender | `age_group` - only with `viewer_percentage` |

## Read them right

- The last two or three days are not there yet: YouTube has not reported them. They are not zeros.
- Compare Shorts with Shorts and long videos with long videos: their retention is not comparable.
- `subscriber_count` is the figure of today and does not follow the date range.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.
