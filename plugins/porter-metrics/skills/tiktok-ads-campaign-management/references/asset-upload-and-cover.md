# Asset upload and cover

### Uploading creatives + getting a cover

**A file on the user's computer** — `prepare_upload(purpose="action", action="tiktok_ads.image_upload", account_id=<ref>)`
and POST the bytes to the URL it returns: the action runs and answers with the `image_id` (same for
`tiktok_ads.video_upload`). Never paste base64 in the chat. For a large video, host the file and use `video_url`.

**A public URL** — pass one or the other, never both:
- `tiktok_ads.video_upload` with `{video_url, upload_type:"UPLOAD_BY_URL", file_name?}`
  → response `data` is an ARRAY; read `data[0].video_id`.
- `tiktok_ads.image_upload` with `{image_url, upload_type:"UPLOAD_BY_URL"}` → `image_id`.
- The URL must be publicly fetchable by TikTok's servers. A host TikTok can't reach
  returns `40914 Failed to fetch url data`; an unprocessable file returns
  `40002 Unable to process the video`. Use a stable public URL and retry.

**Cover for SINGLE_VIDEO** — a video ad needs a cover image:
- `tiktok_ads.video_suggest_cover` with `{video_id}` → a list of candidate cover
  images, each with an `id`. Use one `id` as `image_ids: ["<id>"]` on `tiktok_ads.ad_create`.

**Resolution specs** — the video must meet TikTok's minimum and the cover must
match the video's dimensions, or `tiktok_ads.ad_create` fails with `40002 Unsupported image
size`. Minimums: ~`960x540` (16:9), `540x960` (9:16), `640x640` (1:1) — i.e. use a
real ≥720p video. A tiny/low-res source (e.g. a 320px test clip) is rejected even
if you upload a separate large cover, because the cover must match the small video.
Prefer `tiktok_ads.video_suggest_cover` (its candidates already match the video) over a
hand-uploaded cover.

Asset CDN URLs in responses expire — cache the `video_id`/`image_id`, not the URL.
