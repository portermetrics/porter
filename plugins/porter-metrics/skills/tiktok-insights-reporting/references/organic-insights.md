# Organic insights

### First decide: stored history → `query_data`, live or per-video detail → actions

For **time series and reports** (followers by day over months, views per week, a dashboard)
use `query_data` on the `tiktok-insights` connector: it reads Porter's stored data, costs one
call, and is not bound by TikTok's 60-day look-back. Discover fields with
`list_fields(connector="tiktok-insights")`.

Use the **actions** below for what the store cannot answer: what the profile looks like right
now, this week's daily numbers with no ingestion lag, follower demographics, one video's
retention curve and traffic sources, or an industry benchmark.

`business_id` is auto-filled from the connection — never pass it. `fields` is a JSON array
string; when you request more than the defaults, include the id field (`item_id` for videos).

### Profile — `tiktok_insights.account_get`

`fields`: `display_name`, `username`, `profile_image`, `profile_deep_link`, `bio_description`,
`is_verified`, `is_business_account`, `followers_count`, `following_count`, `total_likes`,
`videos_count`. Real-time. Returns just `display_name` + `profile_image` when `fields` is omitted.

### Daily account metrics — `tiktok_insights.account_insights`

```
execute_action(action="tiktok_insights.account_insights", params={
  "start_date": "2026-08-16", "end_date": "2026-09-14",   # UTC; max 60-day look-back; default = last 7 days
  "fields": "[\"video_views\",\"unique_video_views\",\"profile_views\",\"likes\",\"comments\",\"shares\",\"followers_count\",\"daily_new_followers\",\"daily_lost_followers\",\"daily_total_followers\",\"engaged_audience\",\"bio_link_clicks\",\"email_clicks\",\"phone_number_clicks\",\"address_clicks\",\"app_download_clicks\",\"lead_submissions\"]"
})
```
→ `data.metrics[]`, one object per `date`. Data lands 24–48 h after the day (yesterday may be
empty — say so, do not report zero). Asking beyond 60 days back is rejected: split the ask
(`query_data` for the older part).

### Follower demographics — `tiktok_insights.follower_list`

Same endpoint, audience fields: `audience_countries`, `audience_cities`, `audience_genders`,
`audience_ages`, `audience_activity` (hourly activity, UTC) — each a list of
`{value, percentage}`. Business Accounts only, and only once the account has enough
followers; an empty list is TikTok's answer, not a Porter bug.

### Videos — `tiktok_insights.video_list` / `video_get` / `video_insights`

- `video_list`: `fields` must include `item_id`; useful: `caption`, `create_time`,
  `media_type` (`VIDEO` | `PHOTO`), `is_ad`, `share_url`, `embed_url`, `thumbnail_url`
  (expires), `video_duration`, `likes`, `comments`, `shares`, `favorites`, `reach`,
  `video_views`. `max_count` ≤ 20; paginate with the returned `cursor` (epoch ms) while
  `has_more`. Newest first.
- `video_get`: one post by `video_id` (an `item_id` or a `post_ids[]` entry from a publish),
  same `fields`.
- `video_insights`: the deep per-video metrics — `total_time_watched`, `average_time_watched`,
  `full_video_watched_rate`, `new_followers`, `profile_views`, `website_clicks`,
  `phone_number_clicks`, `email_clicks`, `address_clicks`, `app_download_clicks`,
  `lead_submissions`, `video_view_retention[]` (`second`, `percentage`),
  `impression_sources[]` (`For You`, `Follow`, `Sound`, `Personal Profile`, `Search`, `Others`…),
  `audience_genders` / `audience_countries` / `audience_cities` / `audience_types`
  (`NEW_VIEWER`, `RETURN_VIEWER`, `FOLLOWER_PERCENT`, `NON_FOLLOWER_PERCENT`),
  `engagement_likes[]`. Restrict to specific posts with `video_ids` (JSON array of ids).

All video metrics are **lifetime totals** (no per-day breakdown, no date range) and they stop
updating 365 days after the post was published. Comment texts are a separate call
(`organic-comments` in the tiktok-insights-publishing-and-comments skill).

### Industry benchmark — `tiktok_insights.benchmark_get`

`business_category` (enum, e.g. `BEAUTY`, `FOOD_AND_BEVERAGE`, `SOFTWARE_AND_APPS`,
`PROFESSIONAL_SERVICES`, `SHOPPING_AND_RETAIL`, `MEDIA_AND_ENTERTAINMENT`, `OTHERS` — full
list in the action's params_schema) → `average_likes`, `average_comments`, `average_shares`,
`average_video_count`, `average_follower_count`, `average_follower_growth` (last 30 days),
`average_engagement_rate`, `average_video_views` across Business Accounts in that category.
Compare against `account_get` / `video_list` totals to say "above/below category average".
