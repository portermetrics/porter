# Performance reporting

### Read TikTok Ads performance with `query_data`

`query_data` is the right tool. `tiktok_ads.report_get` exists for live/lifetime
pulls, but it is harder to call and returns raw TikTok JSON. Both return the same
spend for the same account and range (verified).

**1. Get the account.** `list_accounts(connector="tiktok-ads")` → pass its
`account_id` **verbatim**. That value is a long signed token, not the advertiser id.

```
query_data(
  accounts=["<account_id from list_accounts>"],
  metrics=["tiktok_ads_spend","tiktok_ads_impressions","tiktok_ads_clicks",
           "tiktok_ads_ctr","tiktok_ads_cpc","tiktok_ads_conversion"],
  dimensions=["tiktok_ads_campaign_name"],
  date_range={"preset":"last_7_days"},
  order_by=[{"field":"tiktok_ads_spend","direction":"desc"}])
```

**Field names are prefixed `tiktok_ads_`.** Common ones:
`spend`, `impressions`, `clicks`, `ctr`, `cpc`, `cpm`, `reach`, `conversion`,
`cost_per_conversion`, `conversion_rate`, `result`, `cost_per_result`,
`video_play_actions`, `video_watched_2s`, `video_watched_6s`,
`video_views_p25/p50/p75/p100`, `likes`, `comments`, `shares`, `follows`,
`purchase`, `sales_lead`, `app_install`.
Grain dimensions: `campaign_name`, `adgroup_name`, `ad_name`, `stat_time_day`.
Anything else: `list_fields(connector="tiktok-ads", query="…")` (497 metrics).

**`ctr` is a fraction here.** `query_data` returns `0.0047` where TikTok's own UI
and `report_get` say `0.47` (%). Multiply by 100 before showing a percentage.
`cpc`/`cpm`/`spend` are in the account's currency and match the API as-is.

**Never trust `ctr`/`cpc` on a row that merges several campaigns.** Whenever a
grouping collapses more than one campaign into one row, the ratio metrics come
back ADDED instead of recomputed — while `spend`, `clicks` and `impressions` are
summed correctly in that same row, so nothing looks wrong. Measured on TikTok:
two campaign ids sharing a name gave `0.0174 + 0.0137 = 0.0311` where the true
CTR is `0.0158`, and CPC `154.85 + 270.88 = 425.73` where the truth is `198.57`.
The same defect is confirmed on `google-ads` and `facebook-ads`, and it is NOT
limited to duplicate names — grouping by status or channel type does it too.

**So: always recompute ratios yourself** from the volume columns —
`clicks / impressions` for CTR, `spend / clicks` for CPC — whenever the row is
not a single campaign. Ask for `tiktok_ads_spend`, `_clicks` and `_impressions`
alongside any ratio so you can. Grouping by `tiktok_ads_campaign_id`, by day, and
the account total with no dimension at all were measured correct on TikTok.

### If you do use `tiktok_ads.report_get`

Two things reject the call before it reaches TikTok:

- **`account_id` must be the ref from `list_accounts`, never the advertiser id.**
  Passing `1234567890` fails with `account_ref is malformed`. The native
  id still goes in `params.advertiser_id` — both are needed, and they are
  different values.
- **`dimensions` and `metrics` are JSON-encoded STRINGS, not arrays.**
  `"[\"campaign_id\",\"stat_time_day\"]"` — passing a real array fails with
  `param 'dimensions' must be string, got list`.

`data_level` is required: `AUCTION_CAMPAIGN` / `AUCTION_ADGROUP` / `AUCTION_AD`
(or the `RESERVATION_*` variants). Metrics there are unprefixed (`spend`, `ctr`).

### If everything comes back 0 on a TikTok Shop account

GMV Max campaigns do not appear in the regular fields. Before you say the account
is idle, query the `tiktok_ads_gmv_max_*` fields. See `references/gmv-max-reporting.md`.

### If `list_accounts` comes back empty or short

The response's `hint` says why. Two frequent causes: an authorization that
finished without ticking the ad account (re-run `connect_account`), and accounts
belonging to a Porter company where this user has no role — those are filtered
out and counted in the hint, not hidden silently.
