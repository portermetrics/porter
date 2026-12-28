# Gmv max reporting

### TikTok Shop GMV Max with `query_data`

**Zeros on the regular fields are not an idle account.** TikTok reports GMV Max
campaigns (Product GMV Max, LIVE GMV Max) apart from every other campaign type. On
an account whose activity is GMV Max, `tiktok_ads_spend`, `tiktok_ads_impressions`,
`tiktok_ads_clicks` and the onsite shopping fields come back 0 or with no rows,
while Seller Center shows real spend. Before you tell the user the account has no
activity, run the same range with the GMV Max fields. If those also come back 0,
then the account was idle for that range.

```
query_data(
  accounts=["<account_id from list_accounts(connector=\"tiktok-ads\")>"],
  metrics=["tiktok_ads_gmv_max_cost","tiktok_ads_gmv_max_gross_revenue",
           "tiktok_ads_gmv_max_orders","tiktok_ads_gmv_max_roi",
           "tiktok_ads_gmv_max_cost_per_order"],
  dimensions=["tiktok_ads_gmv_max_campaign_name"],
  date_range={"preset":"last_30_days"})
```

**The dimensions you pick set the level:**
- Store: no GMV Max dimension, or `tiktok_ads_gmv_max_store_name` / `_store_id`.
- Campaign: `tiktok_ads_gmv_max_campaign_name`, `_campaign_id`, `_campaign_type`
  (`PRODUCT_GMV_MAX` / `LIVE_GMV_MAX`), `_campaign_status`, `_optimization_mode`,
  `_target_roi`.
- Product (SPU): `tiktok_ads_gmv_max_product_name`, `_product_id`, `_product_status`.

**Metrics:** `tiktok_ads_gmv_max_cost` (spend), `tiktok_ads_gmv_max_net_cost`,
`tiktok_ads_gmv_max_orders` (SKU orders), `tiktok_ads_gmv_max_gross_revenue`,
`tiktok_ads_gmv_max_roi`, `tiktok_ads_gmv_max_cost_per_order`. For LIVE GMV Max:
`tiktok_ads_gmv_max_live_views`, `tiktok_ads_gmv_max_10_second_live_views`,
`tiktok_ads_gmv_max_live_follows`, `tiktok_ads_gmv_max_cost_per_live_view`.
Costs are in the ad account's currency.

**Rules the connector enforces** (it answers with an error naming the field):
- GMV Max fields only combine with date and advertiser fields
  (`tiktok_ads_stat_time_day` and similar). Do not mix them with `tiktok_ads_spend`,
  `tiktok_ads_campaign_name` or any other regular field in the same call. If the
  account runs both kinds of campaign, make two calls and add the two spends up yourself.
- At product level TikTok does not report `tiktok_ads_gmv_max_net_cost` or the LIVE
  metrics. Leave them out of a product breakdown.

**Not available yet. Say so plainly, don't fake it:**
- Video metrics per creative inside GMV Max (2s/6s views, 25–100% completion, ad CTR,
  ad conversion rate). Porter reads GMV Max at store, campaign and product level only.
  The only source today is the Seller Center export.
- Excluding a creative or removing a product from a GMV Max campaign. There is no
  action for it in `list_actions`.
If the user needs either one, offer `request_feature`.
