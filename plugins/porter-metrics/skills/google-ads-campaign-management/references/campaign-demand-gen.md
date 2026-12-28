# Campaign demand gen

### Demand Gen (live-verified end-to-end)

Each step is `execute_action(action="google_ads.<verb>", account_id=<ref>, params={...})`.

1. **google_ads.budget_create** (own, non-shared).
2. **google_ads.campaign_create** → `{name, advertising_channel_type:'DEMAND_GEN',
   campaign_budget:<rn>, status:'PAUSED', bidding_strategy_type:'MAXIMIZE_CONVERSIONS'}`.
   That strategy — and every conversion-based one — needs **conversion tracking
   enabled on the account**, or the create fails with `CONVERSION_TRACKING_NOT_ENABLED`.
   If the account has none, use `TARGET_SPEND` (maximize clicks): it is the only
   non-conversion strategy Demand Gen accepts. `MANUAL_CPC` does **not** work here,
   even though it is fine for Search.
3. **google_ads.adgroup_create** → `{name, campaign:<rn>, status:'PAUSED'}` — **NO `type`**.
   Passing any AdGroupType value is rejected as an invalid enum; Google infers the
   type from the DEMAND_GEN campaign. This is the #1 gotcha for Demand Gen.
4. **Targeting — all of it on the ad group.** `google_ads.adgroup_criterion_create_locations`
   (`{ad_group:<rn>, geo_target_constants:[...]}`), `google_ads.adgroup_criterion_create_languages`
   (`{ad_group:<rn>, language_constants:[...]}`) and
   `google_ads.adgroup_criterion_create_audiences` — **a Demand Gen ad group with no
   audience criteria will not serve**. Do NOT use the campaign criterion actions here:
   Google rejects them on DEMAND_GEN with an unparseable `OWNED_AND_OPERATED` error.
   See `references/campaign-targeting.md`.
5. **Pre-create the assets** the ad type needs (see `references/creative-assets.md`):
   `google_ads.image_upload` for images — marketing (1.91:1), square (1:1),
   portrait (4:5), logo (1:1) — and `google_ads.asset_create_youtube_video` for video.
6. **Create the ad**, one of three shapes:
   * **google_ads.ad_create_demand_gen** (multi-asset, image) → `{ad_group:<rn>,
     status:'PAUSED', final_urls:['https://...'], marketing_images:[<rn>...],
     square_marketing_images:[<rn>...], portrait_marketing_images:[<rn>...],
     logo_images:[<rn>...], headlines:[...], descriptions:[...], business_name:'...'}`.
     Image params take asset resource names; the connector wraps them as `{asset:...}`.
   * **google_ads.ad_create_demand_gen_carousel** → same idea with `carousel_cards`.
   * **google_ads.ad_create_demand_gen_video** → `{ad_group:<rn>, name:'...',
     status:'PAUSED', videos:[<youtube asset rn>...], logo_images:[<rn>...],
     headlines:[...], long_headlines:[...], descriptions:[...],
     business_name:'...', final_urls:['https://...']}`. This is **the** way to run
     video creative in Google Ads today, since VIDEO campaigns can no longer be
     created through the API. The video must already be on YouTube — Google Ads
     cannot upload video bytes.

     `name` and `logo_images` are marked optional by the API and **Google
     rejects the create without either** (`ad.name` REQUIRED, `logo_images`
     TOO_FEW — both hit live). `name` is internal only: it identifies the ad in
     the account, never appears in the served ad, and need not be unique.
