# Schema campaign create

**No conversion tracking → no smart bidding.** Before creating a campaign on,
or switching one (`google_ads.campaign_update`) to, MAXIMIZE_CONVERSIONS,
MAXIMIZE_CONVERSION_VALUE, TARGET_CPA or TARGET_ROAS, confirm the account
tracks conversions: an enabled conversion action and `google_ads_conversions`
above zero over the last 30 days. Without it, say tracking comes first
(`conversion-tracking` in the google-ads-audit skill): a new campaign goes on MANUAL_CPC (Search)
or TARGET_SPEND; an existing one keeps its strategy or MANUAL_CPC
(`campaign_update` accepts only MAXIMIZE_CONVERSIONS, MAXIMIZE_CONVERSION_VALUE,
TARGET_CPA, TARGET_ROAS and MANUAL_CPC).

### `google_ads.campaign_create` (params passed in `execute_action(params={...})`)

Required: `name`, `advertising_channel_type`, `campaign_budget` (resource name
from `google_ads.budget_create`). Default `status` = PAUSED.

**`advertising_channel_type`**: SEARCH, DISPLAY, SHOPPING, VIDEO,
PERFORMANCE_MAX, DEMAND_GEN, LOCAL, SMART, TRAVEL. For App use MULTI_CHANNEL +
`advertising_channel_sub_type=APP_CAMPAIGN`.

**Bidding (flat params, assembled into the nested oneof):**
`bidding_strategy_type` = MAXIMIZE_CONVERSIONS (default), MAXIMIZE_CONVERSION_VALUE,
TARGET_CPA, TARGET_ROAS, TARGET_SPEND, MANUAL_CPC, MANUAL_CPM, MANUAL_CPV.
Companion fields (micros / decimal): `target_cpa_micros`, `target_roas` (e.g. 3.5),
`cpc_bid_ceiling_micros`, `enhanced_cpc_enabled`. The default needs conversion
tracking (above).

**EU political advertising (required by v23):** `contains_eu_political_advertising`
defaults to `DOES_NOT_CONTAIN_EU_POLITICAL_ADVERTISING` — leave it unless the
campaign truly promotes EU political content.

**Shopping settings** (when channel = SHOPPING / retail PMax): `shopping_merchant_id`
(Merchant Center id — REQUIRED for Shopping), `shopping_feed_label`,
`shopping_campaign_priority` (0–2), `shopping_enable_local`.

**App settings** (MULTI_CHANNEL + APP_CAMPAIGN): `app_id`, `app_store`
(GOOGLE_APP_STORE / APPLE_APP_STORE), `app_bidding_goal`.

**Performance Max:** `brand_guidelines_enabled` — when true (account default for
many) Google requires a business-name + square-logo asset linked at creation,
else `REQUIRED_BUSINESS_NAME_ASSET_NOT_LINKED`. Pass `false` to skip.

Network targeting (Search/Display): `network_target_google_search`,
`network_target_search_network`, `network_target_content_network`.
