# Campaign performance max

### Performance Max (live-verified end-to-end)

Each step is `execute_action(action="google_ads.<verb>", account_id=<ref>, params={...})`.

1. **google_ads.budget_create** (own, non-shared).
2. **google_ads.campaign_create** → `{name, advertising_channel_type:'PERFORMANCE_MAX',
   campaign_budget:<rn>, status:'PAUSED', bidding_strategy_type:'MAXIMIZE_CONVERSIONS',
   brand_guidelines_enabled:false}`. (MAXIMIZE_CONVERSIONS/VALUE is the norm for
   PMax; conversion tracking should be set up for real performance.)
3. **Pre-create the assets** (these return resource names):
   - text: `google_ads.asset_create_text` for each headline / long headline /
     description / business name.
   - images: `google_ads.image_upload` for marketing (1.91:1), square (1:1), logo (1:1).
   - video (optional): `google_ads.asset_create_youtube_video`.
4. **google_ads.asset_group_create_pmax** — ONE atomic call that creates the asset
   group AND links all assets, satisfying PMax's minimum-asset validation:
   `{name, campaign:<rn>, status:'PAUSED', final_urls:['https://...'],
   asset_links:[{asset:<rn>, field_type:'HEADLINE'}, ...]}`.
   Minimum Google requires: 3 HEADLINE, 1 LONG_HEADLINE, 2 DESCRIPTION,
   1 BUSINESS_NAME, 1 MARKETING_IMAGE, 1 SQUARE_MARKETING_IMAGE, 1 LOGO.
   The plain `google_ads.asset_group_create` path rejects creation with `NOT_ENOUGH_*` —
   always use `google_ads.asset_group_create_pmax` for the initial group.
