# Field index

Field names use the MCP catalog prefix `google_ads_*`. That is the
only form to put in `query_data.fields`.

### Available across most levels

These live on customer / campaign / ad_group / ad_group_ad and on most
breakdowns and views.

| Field | Notes |
|---|---|
| `google_ads_clicks` | Live on every level plus most breakdowns and views. |
| `google_ads_impressions` | Same coverage as clicks. |
| `google_ads_cost_micros` | Same. Label is "Cost". Already in the account currency (Porter converts micros). Carries an automatic `> 0` filter — see `references/query-footguns.md`. |
| `google_ads_conversions` | Same. Modeled + observed conversions credited by Google's attribution. |
| `google_ads_conversions_value` | Same. Value of `conversions`. |
| `google_ads_all_conversions` | Same. Includes phone calls, store visits, cross-device. |
| `google_ads_all_conversions_value` | Same. Value of `all_conversions`. |
| `google_ads_average_cpc` | Already a per-click ratio. |
| `google_ads_average_cpm` | Per-thousand-impressions ratio. |
| `google_ads_ctr` | Click-through rate. |
| `google_ads_cost_per_conversion` | `cost_micros / conversions`, computed for you. |
| `google_ads_conversion_value_per_cost` | `conversions_value / cost_micros`. The default ROAS field. |
| `google_ads_value_per_conversion` | `conversions_value / conversions`. NOT a ROAS. |

### Identifiers and labels

| Field | Where it lives |
|---|---|
| `google_ads_customer_descriptive_name` | Customer/account level. |
| `google_ads_campaign_name`, `google_ads_campaign_id` | Anywhere the query has campaign granularity. |
| `google_ads_campaign_advertising_channel_type` | The campaign type (SEARCH / PERFORMANCE_MAX / DEMAND_GEN / SHOPPING / DISPLAY / VIDEO / APP / LOCAL / HOTEL / SMART). Live anywhere campaigns are. |
| `google_ads_campaign_advertising_channel_sub_type` | More granular sub-type. |
| `google_ads_ad_group_name`, `google_ads_ad_group_id` | Ad group granularity. |
| `google_ads_ad_group_ad_ad_name` | Individual ad. The name is `ad_group_ad_ad_name`, NOT `ad_name`. |
| `google_ads_customer_id` | Useful when querying several accounts at once. |

### Time dimensions

Adding one forces that row granularity.

| Field | Format |
|---|---|
| `google_ads_date` | `YYYYMMDD` (`20260720`) — NOT ISO with dashes. Measured on the campaign and Shopping resources. |
| `google_ads_week` | ISO week number (1-53). |
| `google_ads_year_month` | `YYYYMM`. |
| `google_ads_year_quarter` | `YYYYQ` (e.g. `20262`). |
| `google_ads_year` | `YYYY`. |
| `google_ads_day_of_week` | `MONDAY`/`TUESDAY`/… |
| `google_ads_day_of_month` | `1`..`31`. |
| `google_ads_month` | Month. For several months use `google_ads_year_month`. |

String comparison is chronological for `date`, `year_month`,
`year_quarter` and `year`. For multi-month comparisons use
`year_month`.

### Breakdowns — one dimension at a time

| Field | Notes |
|---|---|
| `google_ads_device` | MOBILE / DESKTOP / TABLET / CONNECTED_TV. Combines with campaign/ad_group/ad labels. |
| `google_ads_age` | Age bucket. Only on `age_view`. CANNOT combine with `gender`. |
| `google_ads_gender` | Gender bucket. Only on `gender_view`. CANNOT combine with `age`. |
| `google_ads_slot` | Top / side / other (Search slot). |
| `google_ads_geo_target_country` | Country. |
| `google_ads_geo_target_region` | Region / admin area. |
| `google_ads_geo_target_city` | City. |
| `google_ads_geo_target_state` | State (US states, etc.). |
| `google_ads_geo_target_metro` | DMA / metro. |

### Finding anything not listed here

`list_fields(connector="google-ads")` is capped at 500 results and the
catalog is larger, so narrow the call:

```
list_fields(connector="google-ads", field_type="METRIC",
            query="conversion")
```

`field_type` is `METRIC` or `DIMENSION`; the keyword filter is
`query=` — **there is no `search=` parameter** and passing it fails the
whole call with `unexpected_keyword_argument`. `query` matches name and
description. This index plus `references/specialized-reports.md` covers
~95% of reporting questions. Per-account custom fields never appear in
the global catalog — see `references/specialized-reports.md`.
