# Ad comments

### Comments on TikTok ads

- **List** — `tiktok_ads.comment_list` lists ONE ad group per call: `search_value` is the
  ad group id (from `tiktok_ads.adgroup_list`; `search_field` is always `ADGROUP_ID` and
  Porter fills it). It needs `start_time` and `end_time` (`YYYY-MM-DD`, at most 30 days
  apart). Optional filters are arrays: `comment_type` (`ALL` / `COMMENT` / `REPLY`) and
  `comment_status` (`ALL` / `HIDDEN` / `PUBLIC`); sort with `sort_field` (`CREATE_TIME` /
  `LIKES` / `REPLIES` / `SMART`). Each row carries `comment_id`, `content`,
  `comment_status`, `ad_id`, `tiktok_item_id` and the ad's `identity_type` + `identity_id`.
- **Moderate** — `tiktok_ads.comment_status_update` with `comment_ids` and `operation`:
  `HIDDEN` removes them from public view, `PUBLIC` shows a hidden comment again.
  Deleting a comment permanently is not available through Porter yet.
- **Reply** — `tiktok_ads.comment_reply` with `ad_id`, `tiktok_item_id`, `comment_id`,
  `identity_type` and `identity_id` — all from that comment's `comment_list` row — plus the
  `text`: the reply is posted as the ad's identity.

Moderation and replies are writes: summarise what will be hidden or answered and get a
yes before running them. A 403 means **Comment Management** is missing on the
connection or on Porter's app — see `references/error-recovery.md`.
