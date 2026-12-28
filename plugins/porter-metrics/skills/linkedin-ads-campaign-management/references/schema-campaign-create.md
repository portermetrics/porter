# Schema campaign create

### `linkedin_ads.campaign_create`

Pass the signed `account_id` ref to `execute_action`. Created **DRAFT** by default —
a campaign under a DRAFT group CANNOT be created PAUSED (LinkedIn
`CONDITIONAL_INVALID_VALUE`).

**Required (verified against the live API, li-lms-2026-06):**
* `account` — `urn:li:sponsoredAccount:<id>`
* `campaignGroup` — `urn:li:sponsoredCampaignGroup:<id>`
* `name`
* `type` — enum: `SPONSORED_UPDATES`, `SPONSORED_INMAILS`, `TEXT_AD`, `DYNAMIC`
* `costType` — enum: `CPM`, `CPC`, `CPV`, `CPS`
* `locale_country` (ISO 3166 upper, e.g. `US`) + `locale_language` (ISO 639 lower, e.g. `en`)
* `offsiteDeliveryEnabled` (boolean) — REQUIRED. Pass `false` unless you explicitly want LinkedIn Audience Network delivery.
* `schedule_start` (epoch ms) — REQUIRED; LinkedIn 422s without `runSchedule.start`.
* **at least one targeting facet** (see `references/targeting-facets.md`)
* **a budget** — `daily_budget_*` OR `total_budget_*` (total requires `schedule_end`)

**Optional:**
* `objectiveType` — OPTIONAL (campaign creates fine without it), but recommended; it shapes the valid optimization goals/formats. Enum symbols are SINGULAR: `BRAND_AWARENESS`, `ENGAGEMENT`, `JOB_APPLICANTS`, `LEAD_GENERATION`, `WEBSITE_CONVERSION`, `WEBSITE_VISIT`, `VIDEO_VIEW` (the plural forms 422 as "not an enum symbol").
* `politicalIntent` — defaults to `NOT_POLITICAL` (enum: `POLITICAL`, `NOT_POLITICAL`, `NOT_DECLARED`); Porter always sends it, so leave it unless the ad is political.

**Bidding:** `optimizationTargetType` (enum: `MAX_IMPRESSION`, `MAX_CLICK`,
`MAX_CONVERSION`, `MAX_VIDEO_VIEW`, `MAX_LEAD`, `MAX_REACH`, `NONE`,
`TARGET_COST_PER_CLICK`, `TARGET_COST_PER_IMPRESSION`). For manual bidding
(`NONE`) set `unit_cost_amount` + `unit_cost_currency` (the bid). `format` is
optional but should match the content the creative will reference — verified live
for SPONSORED_UPDATES: `STANDARD_UPDATE` (single image / text post), `SINGLE_VIDEO`
(video post), `CAROUSEL` (carousel post), `SPONSORED_UPDATE_EVENT` (event post).
Omitted, the campaign reads back as `format: UNSUPPORTED`. `SINGLE_IMAGE`,
`DOCUMENT` and `EVENT` are NOT enum symbols (422); `TEXT_AD` is a symbol but invalid
for SPONSORED_UPDATES placements.

Money is decimal-string objects — see `references/money-urns-and-ids.md`. The new
campaign id comes back as `id` in the response body.

### `linkedin_ads.campaign_update`
Partial update. Mutable: `name`, `status`, budgets, `unit_cost_*`,
`schedule_start`/`schedule_end`, `optimizationTargetType`,
`offsiteDeliveryEnabled`, and all `targeting_*` / `targeting_exclude_*` facets
(each replaces the existing targeting for that facet). Immutable (create a new
campaign instead): `account`, `campaignGroup`, `type`, `objectiveType`,
`costType`, `format`, `politicalIntent`, `locale_country`, `locale_language`.
