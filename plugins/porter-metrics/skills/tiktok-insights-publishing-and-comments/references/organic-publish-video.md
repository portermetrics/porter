# Organic publish video

### Step 0 — the account and its posting settings

`list_accounts(connector="tiktok-insights")` — the account IS the TikTok profile (one per
authorization). `business_id` is filled in by Porter from the connection: never pass it.

`execute_action(action="tiktok_insights.publish_settings_get")` — read once before writing:
- `max_video_post_duration_sec` (a longer video fails at publish time)
- `comment_disabled` / `duet_disabled` / `stitch_disabled`: when `true` the account cannot
  enable that setting, so you may only send `disable_comment: true` (etc.)
- `privacy_level_options` — only matters for PHOTO posts (see `references/organic-publish-photos.md`);
  video posts have NO privacy level: they are public, or a draft.

### Step 1 — the video must be on a Porter-hosted URL

TikTok fetches `video_url` itself and only from a domain **verified for Porter's TikTok
app**. Any other host (Drive, Dropbox, the client's CDN, a random public link) is rejected
with a URL/domain error — it is not a permissions problem, do not reconnect.

- **A file on the user's computer:** `prepare_upload(purpose="public_url", path="<file name>")` hosts it and
  returns the `asset_url` to use. Cap: 20 MB.
- **A video at another URL:** ask the user to download it and upload it the same way.

File constraints TikTok checks: mp4/mov/webm, ≤1 GB, 3–600 s, ≥360 px on both sides,
23–60 fps. Porter's re-host cap (20 MB) is the tighter one today.

### Step 2 — publish

```
execute_action(action="tiktok_insights.video_publish", params={
  "video_url": "<Porter-hosted URL>",
  "caption": "Text with #hashtags and @mentions (≤2,200 chars, ≤30 mentions)",
  "is_brand_organic": false,      # required boolean: promoting your own business → "Promotional content" label
  "is_branded_content": false,    # required boolean: paid partnership → "Paid partnership" label (wins over the other)
  "disable_comment": false, "disable_duet": false, "disable_stitch": false,
  "thumbnail_offset": 0,          # ms into the video for the cover; ignored when custom_thumbnail_url is set
  "is_ai_generated": false,       # true → permanent "Creator labeled as AI-generated" label
  "upload_to_draft": false        # true → goes to the user's TikTok inbox as a draft; every other post_info field is ignored
})
```
Optional: `custom_thumbnail_url` (Porter-hosted JPG/PNG/WebP ≤20 MB), `location_id` +
`location_name` (both, from `tiktok_insights.publish_location_search` with
`search_query: "Miami"` — matches come from the whole world, pick by `location_address`),
`music_sound_info` (commercial sound id + volume 0–100), `video_original_sound_volume`.

Response: `data.share_id` (`v_pub_url~v1.…`). That is a TASK id, not a post id — the
post does not exist yet.

### Step 3 — poll until it lands

```
execute_action(action="tiktok_insights.publish_status_get", params={"publish_id": "<share_id>"})
```
`data.status`:
- `PROCESSING_DOWNLOAD` → TikTok is fetching and processing the file in its own queue. Usually
  a few minutes, but **drafts (`upload_to_draft: true`) have been seen sitting here ~25 min
  and then arriving** — allow up to ~30 min. Poll every ~10 s at first, then every minute or
  two. It is NOT a failure: tell the user it is still processing on TikTok's side and
  **never re-publish** the same video while it is pending — the first task still lands, so a
  re-send puts a second draft/post on the account and spends one more of its 15 daily posts.
  Past ~30 min with no `FAILED`, ask the user to check the app before deciding anything.
- `PUBLISH_COMPLETE` → done. `data.post_ids[]` may take up to 3 minutes to appear; retry
  once after that. Feed a post id to `tiktok_insights.video_get` for its metrics (24–48 h lag).
- `SEND_TO_USER_INBOX` → the draft is in the user's TikTok inbox; they finish it in the app.
- `FAILED` → `data.reason` (e.g. `frame_rate_check_failed`, `duration_check_failed`,
  `picture_size_check_failed`, `video_pull_failed` = the URL was not fetchable). Fix the
  file, re-publish; do not retry the same URL.

Report the outcome as "published" only on `PUBLISH_COMPLETE`.

### Hashtags and drafts

- `execute_action(action="tiktok_insights.hashtag_suggest", params={"keyword": "skincare", "language": "en"})`
  → 10 `suggestions[]` (`name`, `view_count`), exact match first. `keyword` is ONE word:
  TikTok refuses spaces ("marketing analytics" → 40002); call once per word or join them. Put them in `caption` as
  `#name`; TikTok renders them as plain text but they are indexed.
- **Drafts are the only way to test** without a public post: `upload_to_draft: true`,
  expect `SEND_TO_USER_INBOX`. Use them whenever the user wants to review before it goes
  live, and always for smoke tests.

### Limits and what is NOT possible

- Rate: 6 posts per minute, 15 per day per account; every Accounts API endpoint is
  40 calls/min per account.
- No `privacy_level` on video posts (public or draft only); no scheduling; a published
  post cannot be edited or deleted through the API — the user does that in the TikTok app.
  Say so instead of promising it (`references/organic-support-boundaries.md`).
