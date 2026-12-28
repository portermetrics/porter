# Schema adgroup create

### Schema — `tiktok_ads.adgroup_create`

REQUIRED `params`: `campaign_id`, `adgroup_name`, **`promotion_type`**, `budget`,
`budget_mode`, `schedule_type`, `optimization_goal`, `billing_event`.

- **`promotion_type`** (REQUIRED — TikTok rejects the call without it with
  `40002 Invalid value for promotion_type`): `WEBSITE` (traffic/conversions to a
  site), `APP_ANDROID` / `APP_IOS` (app promotion), `LEAD_GENERATION` (every ad group
  under a LEAD_GENERATION campaign — `WEBSITE` there fails with "promotion destination
  isn't supported").
- `promotion_target_type` (LEAD_GENERATION only): `EXTERNAL_WEBSITE` (form on the
  advertiser's site, with `pixel_id`) or `INSTANT_PAGE` (TikTok instant form).
- `budget` whole-currency number (NO x100), min ~$20/day per ad group.
- `budget_mode`: `BUDGET_MODE_DAY, BUDGET_MODE_TOTAL, BUDGET_MODE_INFINITE`.
- `schedule_type`: `SCHEDULE_FROM_NOW` (ongoing) or `SCHEDULE_START_END` (needs
  `schedule_start_time`/`schedule_end_time`, format `'YYYY-MM-DD HH:MM:SS'`).
- `optimization_goal` + `billing_event`: see `references/objective-optimization-billing.md`.
- Bidding: `bid_type` (default `BID_TYPE_NO_BID` = lowest cost; `BID_TYPE_CUSTOM` needs
  `bid_price`), `pacing` (default `PACING_MODE_SMOOTH`).
- Placement: `placement_type` (default `PLACEMENT_TYPE_AUTOMATIC`); for manual set
  `PLACEMENT_TYPE_NORMAL` + `placements` (`PLACEMENT_TIKTOK`, `PLACEMENT_PANGLE`, …).
- Targeting: `location_ids` (e.g. `["6252001"]` = US, from `tiktok_ads.region_list`),
  `gender` (`GENDER_UNLIMITED`/`GENDER_MALE`/`GENDER_FEMALE`), `age_groups` (`AGE_18_24` …),
  `languages`, `operating_systems` (`ANDROID`/`IOS`), `interest_category_ids`,
  `interest_keyword_ids`, `audience_ids`, `excluded_audience_ids`.
- Conversions: `pixel_id` + `optimization_event` (WEB_CONVERSIONS), `app_id` (APP_PROMOTION).

Fixed at create (use a new ad group to change): `optimization_goal`, `billing_event`,
`schedule_type`, `placement_type`, `promotion_type`, conversion wiring. Response: `data.adgroup_id`.
