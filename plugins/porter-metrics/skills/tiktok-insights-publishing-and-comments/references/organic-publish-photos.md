# Organic publish photos

### Before the call

1. `read_action(action="tiktok_insights.publish_settings_get")` → `privacy_level_options`.
   A public account offers `PUBLIC_TO_EVERYONE`, `MUTUAL_FOLLOW_FRIENDS`, `SELF_ONLY`; a
   private account offers `FOLLOWER_OF_CREATOR`, `MUTUAL_FOLLOW_FRIENDS`, `SELF_ONLY`.
   Send only a value from that list.
2. Every image must be on a Porter-hosted URL: `prepare_upload(purpose="public_url", path="<file name>")` per
   file returns its `asset_url`. TikTok fetches only from Porter's verified domain, so any other URL fails.
   JPG/JPEG/WebP, ≤20 MB each, up to 1080×1920 or 1920×1080.
3. **TikTok does not accept PNG.** Porter converts the images it hosts to JPEG before calling TikTok. If a
   400 still names `photo_images[i]` as PNG/GIF/HEIC, nothing was posted: upload that file again with
   `convert_to_jpeg: true` and send the new `asset_url`.

### The call

```
execute_action(action="tiktok_insights.photo_publish", params={
  "photo_images": ["<url1>", "<url2>", …],   # 1–35 Porter-hosted URLs, in carousel order
  "photo_cover_index": 0,                     # which image is the cover
  "privacy_level": "SELF_ONLY",               # REQUIRED — from publish_settings_get
  "title": "≤90 chars",
  "caption": "≤4,000 chars, #hashtags and @mentions render as plain text",
  "auto_add_music": false,                    # true → TikTok picks a recommended track (changeable in-app)
  "is_brand_organic": false, "is_branded_content": false,   # required booleans, same labels as video
  "disable_comment": false,
  "is_draft": false                           # true → draft in the user's inbox; only title/caption survive
})
```
Optional: `music_sound_info.music_sound_id` (commercial music library id), `location_id` +
`location_name` (both, from `tiktok_insights.publish_location_search` with `search_query`).

Response: `data.share_id` (`p_pub_url~v1.…`) → poll exactly like a video:
`read_action(action="tiktok_insights.publish_status_get", params={"publish_id": "<share_id>"})`
until `PUBLISH_COMPLETE` (`post_ids[]`, up to 3 min late) / `SEND_TO_USER_INBOX` (draft) /
`FAILED` (`reason`).

A `share_id` only means TikTok queued the post. Tell the user it is live **only after**
`PUBLISH_COMPLETE`; until then say it is processing. A `FAILED` with
`file_format_check_failed` means an image was not JPG/JPEG/WebP: upload it again as JPEG with `prepare_upload`
and publish again.

### Testing and safety

- To try the flow without anyone seeing it: `privacy_level: "SELF_ONLY"` (a real post only
  the account sees) or `is_draft: true`. Never use `PUBLIC_TO_EVERYONE` in a test.
- Same quotas as video: 6 posts/min, 15/day per account.
- Photo posts appear in `tiktok_insights.video_list` with `media_type: PHOTO`; a published
  post cannot be edited or deleted through the API.
