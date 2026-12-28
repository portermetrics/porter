# Schema adgroup create

### `google_ads.adgroup_create` (params passed in `execute_action(params={...})`)

Required: `name`, `campaign` (campaign resource name). `status` default ENABLED.

**`type`** — match the campaign's channel:
* SEARCH → `SEARCH_STANDARD`
* DISPLAY → `DISPLAY_STANDARD`
* SHOPPING → `SHOPPING_PRODUCT_ADS`
* VIDEO → `VIDEO_RESPONSIVE` / `VIDEO_BUMPER` / `VIDEO_TRUE_VIEW_IN_STREAM` / …

**Demand Gen: OMIT `type` entirely.** The AdGroupType enum has no Demand Gen
value — passing `DEMAND_GEN_AD` (or any guess) is rejected as an invalid enum.
Create the ad group with just `name` + `campaign` (+ status); Google infers the
type from the DEMAND_GEN campaign. (Live-verified.)

**App: do NOT create an ad group.** App campaigns auto-create one;
`google_ads.adgroup_create` returns `OPERATION_NOT_PERMITTED_FOR_CONTEXT`. Use
`google_ads.adgroup_list` to find the auto-created group and place the app ad in it.

Bids (optional): `cpc_bid_micros` (Search/Display), `cpm_bid_micros` (Display),
`target_cpa_micros` (ad-group-level override). All in micros.
