# Organic error recovery

### Read the envelope, not the prose

TikTok answers HTTP 200 with a non-zero `code` for every business error. Porter's gateway
turns that into a real status and writes three facts into the result: `tiktok_code` (TikTok's
integer), `tiktok_reason` (an enum) and, on a permission denial, `missing_permission` (the
name of the permission on Porter's TikTok app). `status: "error"` in the envelope is the
signal — a `success` never carries a non-zero code any more.

| Status / reason | Meaning | What to do |
|---|---|---|
| 401 · `TOKEN_INVALID` (`tiktok_code` 40105) · `reauth_required: true` | The stored authorization is dead: revoked, or its refresh token expired (TikTok refresh tokens last 365 days). Porter already tried to renew it. | Ask the user to reconnect the TikTok account — `connect_account(connector="tiktok-insights")` or the `reauth_url` in the result — then retry ONCE. Same error right after reconnecting → offer `report_bug`: show the text and wait for a yes. |
| 403 · `PERMISSION_DENIED` · `missing_permission` | The connection was granted before the app had that permission (e.g. `Manage Account Comment`, `Video Publish`, `Photo Publish`, `Auth Code Management`), and TikTok tokens never gain permissions on their own. | Reconnect (same as above) so the consent screen includes it; retry once. Still denied → Porter's TikTok app itself lacks the permission in the TikTok for Business portal: offer `report_bug` (show the text and wait for a yes), do not loop. |
| `publish_status_get` → `FAILED` + `reason` | TikTok downloaded the file and rejected it: `frame_rate_check_failed`, `duration_check_failed`, `picture_size_check_failed`, `file_format_check_failed` (photo not JPG/JPEG/WebP), `video_pull_failed`, `spam_risk_*`… | Name the reason to the user; fix the file (fps 23–60, 3–600 s, ≥360 px; photos to JPEG) and publish again. Do not re-poll a FAILED task. |
| 400 · `tiktok_code` 40002-style validation | A param TikTok refused: a `privacy_level` not in `publish_settings_get`, `disable_duet: false` on an account whose `duet_disabled` is true, a caption over the limit, `location_id` without `location_name`, `text` and `image_uri` both missing on a comment. | Fix the param; the action's `params_schema` and the publish skills list every constraint. |
| 400 · `PARAM_MISSING` | A required TikTok param was not sent (e.g. `search_query` on `publish_location_search`). | Fix the call from the action's `params_schema`; not a retry. |
| 400 · `KEYWORD_HAS_SPACE` on `hashtag_suggest` | TikTok suggests hashtags for ONE word. | Call once per word, or join them (`marketinganalytics`). |
| 400 · `AUTH_CODE_NOT_FOUND` on `post_authorize_status` / `post_authorize_renew` | The post never had a Spark Ads code, or it was deleted. | `post_authorize_set` with `is_ad_promotable: true` creates one; it is an answer, not a failure. |
| 429 · `RATE_LIMITED` | 40 calls/min per account per endpoint, or the app-wide quota. | Wait ~30 s and retry the same call; batch moderation loops. |
| 400 with "6 posts per minute" / "15 posts per day" wording | Publishing quota of the account. | Stop publishing for the day and tell the user; do not queue retries. |
| 502 · `tiktok_code` 5xxxx | TikTok-side failure. | Retry once after a short pause; check `publish_status_get` before re-publishing so nothing lands twice. |

### Things that look like errors but are answers

- Empty `metrics[]` for yesterday: TikTok publishes daily account metrics 24–48 h late.
- Empty `audience_*` lists: demographics need a Business Account with enough followers.
- `post_ids` missing on `PUBLISH_COMPLETE`: retry `publish_status_get` after up to 3 minutes.
- `publish_status_get` stuck on `PROCESSING_DOWNLOAD` for many minutes: TikTok's queue, not
  a failure — drafts have taken ~25 min and then arrived. Keep polling (up to ~30 min) and
  never re-publish while it is pending; only `FAILED` ends the task.
- `post_authorize_status` erroring on a post that never had a code: generate one with
  `post_authorize_set` first.

### Never

- Never retry a write that answered `status: "error"` without changing something — the
  error is TikTok's verdict, not a timeout.
- Never claim a scope is or is not granted from memory: the 401/403 rows above are the only
  evidence, and reconnecting is the only fix the user has.
