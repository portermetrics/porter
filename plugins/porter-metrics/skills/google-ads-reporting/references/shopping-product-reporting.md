# Shopping product reporting

### Product fields live on the Shopping resource only

`google_ads_product_*` is served by `shopping_performance_view`. If the field
set does not identify that resource, the query is routed to the account,
campaign or ad-group table and the Google Ads API rejects the WHOLE call:

```
Cannot select or filter on the following segments:
'segments.product_item_id'(could not support requested resources: 'CUSTOMER')
```

The resource named in the parentheses is whatever the query landed on
(`CUSTOMER`, `CAMPAIGN`, `AD_GROUP`). It is not transient — re-running the
same field list always fails.

**Pin the query to the Shopping resource with `google_ads_product_brand`.**
Brand exists only there, so adding it to `dimensions` moves the whole query
onto `shopping_performance_view` and every other product field comes back.
`google_ads_product_category_level` and `google_ads_product_type_level` pin it
the same way. Keep the pin in the call even if the user did not ask for brand —
an extra column is cheaper than a failed query.

### The call that works

```
query_data(
  accounts=[<google-ads account id from list_accounts>],
  metrics=["google_ads_impressions", "google_ads_clicks",
           "google_ads_conversions", "google_ads_conversions_value"],
  dimensions=["google_ads_product_item_id", "google_ads_product_title",
              "google_ads_product_brand"],
  date_range={"preset": "last_30_days"},
  order_by=[{"field": "google_ads_conversions_value", "direction": "desc"}],
  limit=300)
```

`cost_micros` is deliberately NOT in that list: it drags an automatic `> 0`
filter (`references/query-footguns.md`), and "which products get impressions" is a
coverage question. Ask for cost in a second call when the user wants spend.

**Keep the field set small.** Around 7 metrics × 4 dimensions with
`limit=1000` the call times out (`Tool call timed out waiting for server
response`); ~4 metrics × 3 dimensions is comfortable. And `limit` caps at 1000
with **no cursor** — a catalog of thousands of SKUs comes back
`truncated: true`. Say the list is partial and by what rule you cut it
(`order_by` + top N), never present it as the whole catalog.

### The product dimensions

| Field | What it is |
|---|---|
| `google_ads_product_item_id` | The **offer id** from the Merchant Center feed (for example `SKU_12345`). This is what a user means by "the product". |
| `google_ads_product_title` | Title as it stands in the feed. |
| `google_ads_product_brand` | Brand. Doubles as the resource pin. |
| `google_ads_product_category_level`, `google_ads_product_type_level` | Google category / your feed's product type. Come back as resource names (`productCategoryConstants/LEVEL1~469`), not labels. |
| `google_ads_product_condition`, `_channel`, `_channel_exclusivity`, `_country` | Feed attributes. |
| `google_ads_product_custom_attribute_index`, `_value` | Custom labels 0-4. |
| `google_ads_product_merchant_id`, `_aggregator_id`, `_store_id`, `_language`, `_feed_label` | Merchant Center / feed identifiers. `_language` is a resource name (`languageConstants/1003`). |

### Shopping-only metrics

`google_ads_orders`, `google_ads_revenue_micros`, `google_ads_units_sold`,
`google_ads_gross_profit_micros`, `google_ads_gross_profit_margin`,
`google_ads_cost_of_goods_sold_micros`, plus the `cross_sell_*` and `lead_*`
variants. They depend on conversion value and cost-of-goods data configured in
Merchant Center; without it they return `0`, not an error. The everyday
metrics (`impressions`, `clicks`, `cost_micros`, `conversions`,
`conversions_value`) all work here too.

### Units — read this before quoting a number

- **The `_micros` fields do NOT come back in micros.** Porter already divides
  by 1e6, so the value is in the account's currency. Verified against the raw
  API: `188341056` micros arrives as `188.341056`. Dividing again by 1e6 makes
  the figure a million times too small. The account currency is not in the
  response — read it with `google_ads_customer_currency_code`.
- **`google_ads_orders` and `google_ads_units_sold` come back fractional**
  (`1.638324`, `40.9581`): they are modeled/attributed values, not counts.
  Round for display and say they are attributed.
- **`conversions_value` and `revenue_micros` are not the same number.**
  Measured on one product: `4385635` vs `1912502`. `conversions_value` is the
  value Google's attribution credits; `revenue_micros` is the Shopping revenue
  tied to the feed. Pick one for "what sells most" and say which.

### Reading the rows

- **The row with an empty offer id is real data.** It is the Shopping / PMax
  traffic Google did not attribute to a single product, and it can carry a
  large share of the impressions (74,690 of them on the account this skill was
  measured against). Do not present it as a product and do not drop it
  silently — name it.
- `google_ads_ad_group_name` returns **0 rows and no error** on this resource.
  Break down by `google_ads_campaign_name`, which does return rows.
- `google_ads_date` comes back as `YYYYMMDD` (`20260720`).
- Row order is not stable without `order_by` — the same query returned the
  same rows in a different order twice in a row.

### The user says "Shopping"; the account often has none

Product rows come from SHOPPING **and** Performance Max campaigns fed by
Merchant Center — and a PMax-only account is the common case. Fingerprint
first with `google_ads_campaign_name +
google_ads_campaign_advertising_channel_type`, so you can tell the user which
campaigns the product data actually comes from instead of looking for a
"Shopping" campaign that does not exist. An account with neither type returns
0 rows: that is its shape, not a failure (`references/campaign-types.md`).

Keywords, search terms, Quality Score, asset groups and age/gender live on
other resources and cannot be mixed with product fields: that combination
returns "The selected fields cannot be combined"
(`references/field-combinations.md`).
