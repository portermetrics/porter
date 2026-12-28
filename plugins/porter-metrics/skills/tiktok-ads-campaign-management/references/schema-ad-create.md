# Schema ad create

### Schema — `tiktok_ads.ad_create`

REQUIRED `params`: `adgroup_id`, `ad_name`. Pass creative fields FLAT; Porter wraps
them into the TikTok `creatives:[{...}]` array. Response: `data.ad_ids` (an ARRAY —
read element 0).

Creative params:
- `ad_format` (default `SINGLE_VIDEO`): `SINGLE_VIDEO, SINGLE_IMAGE, CAROUSEL`.
- `video_id` (from `tiktok_ads.video_upload`, required for `SINGLE_VIDEO`).
- `image_ids` (array): the cover for a video (from `tiktok_ads.video_suggest_cover`), or
  the image(s) for `SINGLE_IMAGE`/`CAROUSEL`.
- `identity_id` + `identity_type` — REQUIRED. `CUSTOMIZED_USER` is no longer
  accepted; use `TT_USER` / `BC_AUTH_TT`, or a Spark post via `tiktok_item_id`.
  See `references/identity-requirement.md`.
- `ad_text`: the caption shown to users.
- `call_to_action`: `LEARN_MORE, SHOP_NOW, SIGN_UP, DOWNLOAD, CONTACT_US,
  APPLY_NOW, BOOK_NOW, GET_QUOTE, SUBSCRIBE, ORDER_NOW, VIEW_MORE`.
- `landing_page_url` (required for TRAFFIC/WEB_CONVERSIONS).
- `display_name` (brand name, ≤20 chars), `deeplink`, `click_tracking_url`,
  `impression_tracking_url`.
- `tiktok_item_id`: the organic post ID for Spark Ads (instead of video_id+identity).

Fixed at create: `ad_format`, identity binding, `tiktok_item_id`.
