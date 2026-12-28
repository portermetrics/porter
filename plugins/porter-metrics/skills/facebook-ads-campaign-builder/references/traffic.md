# Traffic

### TRAFFIC to a website — the deltas over the master flow

- Campaign: `objective: OUTCOME_TRAFFIC`, `special_ad_categories: ["NONE"]`, `PAUSED`.
- Ad set: `destination_type: WEBSITE`, `optimization_goal: LINK_CLICKS` — or
  `LANDING_PAGE_VIEWS` when the pixel already reports landing-page views — `billing_event:
  IMPRESSIONS`, `daily_budget_amount` = the user's number ("$50/day" → `50`).
- Ad: write the copy — `message` (primary text) and `headline` — on every `facebook_ads.ad_create`;
  without them the ad ships with an empty headline. `link` is the destination and is required.
  UTMs go in `url_tags`
  (`utm_source=facebook&utm_medium=paid`), not baked into `link`. CTA `LEARN_MORE` by default,
  `SHOP_NOW` / `GET_OFFER` for commerce.
- Stories / Reels perform better with a 9:16 asset: per-placement assets are in
  `references/several-images-or-videos.md`.

**Ad set** — `facebook_ads.adset_create`:

```json
{"campaign_id": "<campaign_id>", "name": "US 25-55", "optimization_goal": "LINK_CLICKS",
 "billing_event": "IMPRESSIONS", "destination_type": "WEBSITE", "daily_budget_amount": 50,
 "targeting_countries": ["US"], "targeting_age_min": 25, "targeting_age_max": 55, "status": "PAUSED"}
```

**Ad** — `facebook_ads.ad_create`, always with its copy:

```json
{"adset_id": "<adset_id>", "name": "US 25-55 - Banner", "page_id": "<page_id>",
 "message": "Discover our new collection.", "headline": "Free shipping on $80+",
 "image_hash": "<hash>", "link": "https://yourstore.com/", "url_tags": "utm_source=facebook&utm_medium=paid",
 "cta_type": "LEARN_MORE", "status": "PAUSED"}
```
