# Campaign search

### Search campaign (live-verified end-to-end)

Each step is `execute_action(action="google_ads.<verb>", account_id=<ref>, params={...})`
— the object shown is the `params`.

1. **google_ads.budget_create** → `{name, amount_micros, delivery_method:'STANDARD', explicitly_shared:false}`
2. **google_ads.campaign_create** → `{name, advertising_channel_type:'SEARCH', campaign_budget:<budget rn>,
   status:'PAUSED', bidding_strategy_type:'MANUAL_CPC'}` (MANUAL_CPC needs no
   conversion tracking; use MAXIMIZE_CONVERSIONS only if the account tracks conversions).
3. **google_ads.adgroup_create** → `{name, campaign:<campaign rn>, type:'SEARCH_STANDARD',
   cpc_bid_micros:'500000', status:'PAUSED'}`. Example bid: micros are millionths, so `500000` is 0.50 in the
   account currency and `1000000` is 1. Take the bid from the user, never from this example
4. **google_ads.keyword_create** → `{ad_group:<ag rn>, keyword:{text, match_type}}` — match_type
   BROAD / PHRASE / EXACT. One call per keyword (or batch per the schema).
5. **google_ads.ad_create** (Responsive Search Ad) → `{ad_group:<ag rn>, status:'PAUSED',
   headlines:[...3-15...], descriptions:[...2-4...], final_urls:['https://...'],
   path1, path2}`. Headlines/descriptions are strings or `{text, pinned_field}`
   for pinning (`HEADLINE_1..3`, `DESCRIPTION_1..2`). path1/path2 live inside the
   RSA, max 15 chars each.
6. Activate only after showing the total budget and getting a yes of its own (status ENABLED, reverse order).
