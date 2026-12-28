# Connector support boundaries

### Google Ads deployment — support envelope (live-verified)

These action refs are the `google_ads.<verb>` you pass to
`execute_action(action=…)` (discover them with `list_actions`).

**Fully supported end-to-end (created against a real account):**
* **Search** — budget → campaign(SEARCH) → ad group(SEARCH_STANDARD) →
  `google_ads.keyword_create` → `google_ads.ad_create` (Responsive Search Ad).
  See `references/campaign-search.md`.
* **Performance Max** — campaign(PERFORMANCE_MAX) → `google_ads.asset_group_create_pmax`
  (atomic: asset group + the minimum asset set in one call). See
  `references/campaign-performance-max.md`.
* **Demand Gen** — campaign(DEMAND_GEN) → ad group **without a type** → audience
  criteria → `google_ads.ad_create_demand_gen` (images),
  `_demand_gen_carousel`, or `_demand_gen_video` (YouTube video assets).
  See `references/campaign-demand-gen.md`.

**Targeting is a separate step, not part of campaign_create.** Locations, languages
and audiences are criterion resources
(`google_ads.campaign_criterion_create_locations` / `_create_languages` /
`_create_audiences`, `google_ads.adgroup_criterion_create_audiences`). A campaign
created without them targets the whole world. See `references/campaign-targeting.md`.

**Supported, but needs external setup:**
* **Shopping** — the structure works, but the campaign needs a **Merchant Center**
  account linked via `shopping_merchant_id` (and products in it). Without it the
  API returns `RESOURCE_NOT_FOUND`. Confirm the user has Merchant Center linked
  before attempting.

**Workflow quirks (not a bug — handle, don't fight):**
* **App** — App campaigns (`advertising_channel_type=MULTI_CHANNEL`,
  `advertising_channel_sub_type=APP_CAMPAIGN`) **auto-create their ad group**.
  Creating one by hand fails with `OPERATION_NOT_PERMITTED_FOR_CONTEXT`. Create
  the campaign, then `google_ads.adgroup_list` to find the auto-created ad group
  and add the app ad there.

**Platform limits (cannot do today):**
* **Video campaigns** — creating a Video campaign via the Google Ads API returns
  `MUTATE_NOT_ALLOWED` for every sub_type/bidding combination. Google has folded
  video inventory into Demand Gen, so **don't escalate this to the UI**: run the
  video creative as a **Demand Gen** campaign with
  `google_ads.ad_create_demand_gen_video`. See `references/campaign-demand-gen.md`.
* **Uploading video bytes** — not possible; the video must already be on YouTube
  and is referenced by id via `google_ads.asset_create_youtube_video`. This is the
  one genuine dead end: if the videos are not on YouTube yet, the user has to upload
  them there first (a private video cannot run in Google Ads).
