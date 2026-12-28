# Objective optimization billing

### TikTok objective × optimization × billing

The ad-group `optimization_goal` must be compatible with the campaign
`objective_type`; TikTok derives/validates `billing_event` from the goal and
rejects mismatches with a `40002` parameter error.

| objective_type | adgroup optimization_goal | billing_event | promotion_type | needs |
|---|---|---|---|---|
| `TRAFFIC` | `CLICK` | `CPC` (or `OCPM`) | `WEBSITE` | landing_page_url |
| `WEB_CONVERSIONS` | `CONVERT` | `OCPM` | `WEBSITE` | pixel_id + optimization_event |
| `VIDEO_VIEWS` | `VIDEO_VIEW` | `CPV` | `WEBSITE` | — |
| `REACH` | `REACH` | `CPM` | `WEBSITE` | — |
| `ENGAGEMENT` | `ENGAGEMENT`/`FOLLOW` | `OCPM` | `WEBSITE` | identity |
| `APP_PROMOTION` | `INSTALL` / `IN_APP_EVENT` | `OCPM` | `APP_ANDROID`/`APP_IOS` | app_id + app_promotion_type |
| `LEAD_GENERATION` (website form) | `LEAD_GENERATION` | `OCPM` | `LEAD_GENERATION` | `promotion_target_type: EXTERNAL_WEBSITE` + pixel_id + landing_page_url |
| `LEAD_GENERATION` (instant form) | `LEAD_GENERATION` | `OCPM` | `LEAD_GENERATION` | `promotion_target_type: INSTANT_PAGE` + page_id (see `references/lead-forms.md`) |

Under `LEAD_GENERATION`, `promotion_type: WEBSITE` is rejected with "promotion
destination isn't supported": the destination goes in `promotion_target_type`.

`objective_type` enum (campaign): `REACH, TRAFFIC, VIDEO_VIEWS, LEAD_GENERATION,
ENGAGEMENT, APP_PROMOTION, WEB_CONVERSIONS, PRODUCT_SALES`.
`optimization_goal` enum (ad group): `CLICK, CONVERT, REACH, INSTALL, VALUE,
VIDEO_VIEW, IN_APP_EVENT, LEAD_GENERATION, ENGAGEMENT, FOLLOW, PROFILE_VISIT,
LIKE, COMMENT, SHARE`. `billing_event`: `CPC, CPM, CPV, OCPM`.

When unsure, prefer `OCPM` (optimized) — it is valid for most conversion-style
goals. Always pass `promotion_type` (required on `tiktok_ads.adgroup_create`).
