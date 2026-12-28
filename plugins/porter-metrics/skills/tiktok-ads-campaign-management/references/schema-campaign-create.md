# Schema campaign create

### Schema — `tiktok_ads.campaign_create`

REQUIRED `params`: `campaign_name`, `objective_type` (plus `account_id=<ref>` on
`execute_action`).

Key optional params:
- `objective_type` (immutable): `REACH, TRAFFIC, VIDEO_VIEWS, LEAD_GENERATION,
  ENGAGEMENT, APP_PROMOTION, WEB_CONVERSIONS, PRODUCT_SALES`.
- `budget_mode` (default `BUDGET_MODE_DAY`): `BUDGET_MODE_DAY, BUDGET_MODE_TOTAL,
  BUDGET_MODE_INFINITE`. Use `BUDGET_MODE_INFINITE` when budget is on the ad group (ABO).
- `budget`: whole-currency number (NO x100). Required unless `BUDGET_MODE_INFINITE`.
- `budget_optimize_on` (boolean): CBO. When `true`, set a campaign `budget` + `budget_mode`
  and leave budget off the ad groups.
- `operation_status` (default `DISABLE`): `ENABLE, DISABLE`. Keep `DISABLE` until the end.
- `app_promotion_type` (`APP_INSTALL`/`APP_RETARGETING`): required when objective is APP_PROMOTION.
- `special_industries`: `HOUSING, CREDIT, EMPLOYMENT` when applicable.

Response: `data.campaign_id`. To change status/delete later use `tiktok_ads.campaign_status_update`
(`operation_status` ENABLE/DISABLE/DELETE) — `tiktok_ads.campaign_update` only edits
name/budget/special_industries.
