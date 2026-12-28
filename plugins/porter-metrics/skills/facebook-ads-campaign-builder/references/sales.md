# Sales

### SALES — the deltas over the master flow

- Discover `pixel_id` with `facebook_ads.pixel_list`.
- Campaign: `objective: OUTCOME_SALES`.
- Ad set: `optimization_goal: OFFSITE_CONVERSIONS`, `destination_type: WEBSITE`,
  `promoted_object_pixel_id` + `promoted_object_custom_event_type: PURCHASE` (or
  `ADD_TO_CART`, `INITIATED_CHECKOUT`, `COMPLETE_REGISTRATION`…; full enum in
  `references/params-ad-set.md`). Without both Meta won't optimise.
- Ad: `link` to the product page, CTA `SHOP_NOW` (`BUY_NOW` for direct purchase), and its copy.

```json
{"campaign_id": "<campaign_id>", "name": "US - Purchase", "optimization_goal": "OFFSITE_CONVERSIONS",
 "billing_event": "IMPRESSIONS", "destination_type": "WEBSITE", "daily_budget_amount": 40,
 "promoted_object_pixel_id": "<pixel_id>", "promoted_object_custom_event_type": "PURCHASE",
 "targeting_countries": ["US"], "status": "PAUSED"}
```

```json
{"adset_id": "<adset_id>", "name": "US - Purchase - Banner", "page_id": "<page_id>",
 "message": "Your new running shoes, delivered in 2 days.", "headline": "20% off this week",
 "image_hash": "<hash>", "link": "https://yourstore.com/product", "cta_type": "SHOP_NOW",
 "status": "PAUSED"}
```

**Custom conversion** (a named rule like "Purchase V2", not a standard event):
- List them with `facebook_ads.customconversion_list` — live from Meta. There is NO "sync to
  Porter" and no manual registration; never tell the user otherwise.
- An empty list means the conversion lives on another ad account or at Business / pixel level
  without being assigned to this account (fix in Business Settings), not a Porter problem.
- Optimise with `promoted_object_custom_conversion_id: "<id>"` INSTEAD of
  `promoted_object_custom_event_type`; `pixel_id` is optional then.

**Cold pixel** (under ~50 purchases a week): the ad set delivers but barely optimises. Suggest a
higher-funnel event (`ADD_TO_CART`, `INITIATED_CHECKOUT`) until there is purchase volume.
Advantage+ Shopping is not available through the API — `not-supported` in the facebook-ads-troubleshooting skill.
