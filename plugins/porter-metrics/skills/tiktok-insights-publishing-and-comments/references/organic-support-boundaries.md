# Organic support boundaries

### Supported (tiktok-insights, `execute_action`)

| Need | Action(s) |
|---|---|
| Publish a video (public) or upload it as a draft | `tiktok_insights.video_publish` → `publish_status_get` |
| Publish a photo carousel with a privacy level | `tiktok_insights.photo_publish` → `publish_status_get` |
| Posting constraints of the account | `tiktok_insights.publish_settings_get` |
| Hashtag ideas, location tags | `tiktok_insights.hashtag_suggest`, `tiktok_insights.publish_location_search` |
| Read comments and replies | `tiktok_insights.comment_list`, `comment_reply_list` |
| Comment, reply (text or image), like, hide/unhide, delete own comment | `comment_create`, `comment_reply`, `comment_image_upload`, `comment_like`, `comment_hide`, `comment_delete` |
| Profile, daily account metrics (60-day window), follower demographics | `account_get`, `account_insights`, `follower_list` |
| Posts and their lifetime metrics, one post's deep insights | `video_list`, `video_get`, `video_insights` |
| Industry averages | `benchmark_get` |
| Spark Ads authorization code of a post | `post_authorize_set`, `post_authorize_status`, `post_authorize_renew`, `post_authorize_delete` |
| Historical time series for reports | `query_data` on the `tiktok-insights` connector (stored data) |

### NOT supported — TikTok's Accounts API has no endpoint for it

- **Delete, edit or unpublish a post** (caption, cover, privacy, comments toggle after publishing).
  The user does it in the TikTok app. Hiding a post is not possible either.
- **Schedule a post** for later. Publish now, or upload a draft the user finishes in-app.
- **Privacy level on a video post** (only photo posts have `privacy_level`).
- **Daily metrics per video** — video metrics are lifetime totals; only account metrics are
  daily. Account metrics reach back at most 60 days (use `query_data` for more).
- **Pin a comment**, reply to a comment on someone else's video, delete another person's
  comment (hide it instead), read comments on videos the account does not own.
- **Direct messages, inbox, mentions/tags feed, followers list by name**, another brand's
  account (public research is `tiktok-research`, not this connector).
- **TikTok Shop, LIVE, Creator Marketplace, sounds library search** — different products
  and apps; none of them is behind this connection.
- **Videos above 20 MB** through Porter's re-host today (TikTok allows 1 GB). Say so and
  offer a draft from a smaller cut, or the TikTok app.

### When the user asks for one of those

Say plainly that TikTok's API does not expose it, name the closest supported path (draft
instead of schedule, hide instead of delete, `query_data` instead of a 90-day window,
`tiktok-ads` for paid promotion) and, if it is a recurring need, `request_feature`. Do not
try adjacent actions "just in case": there is no hidden action, and every write here is
public the moment it succeeds.
