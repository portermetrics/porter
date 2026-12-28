# Attribution windows

Conversions per attribution window are their own metrics. Never
parse the `action_type` breakdown blob for them — the per-window
numbers inside it are Meta's raw array, not a column to report on.

### The window suffixes

Take the conversion's field and append the window:

```
(no suffix)            the ad set's configured window (what Ads Manager shows)
_1d_click              1-day click
_1d_click_1d_view      1-day click + 1-day view
_7d_click              7-day click
_28d_click             28-day click
```

Examples: `facebook_ads_purchase_7d_click`, `facebook_ads_lead_28d_click`,
`facebook_ads_offsite_conversion_fb_pixel_purchase_1d_click_1d_view`,
`facebook_ads_value_omni_purchase_7d_click`,
`facebook_ads_purchase_roas_purchase_28d_click`. ROAS destinations and
which ones carry windows: `references/roas.md`.

### Finding them

```
list_fields(connector="facebook-ads", query="attribution")
list_fields(connector="facebook-ads", query="purchase attribution")
list_fields(connector="facebook-ads", query="lead_7d_click")
```

`attribution` lists the windowed fields; add the conversion to narrow
it. Take the exact id from the result.

### What does not exist — say so, do not approximate

- **No view-only window.** `1d_view` exists only combined with
  `1d_click`. Do not subtract `_1d_click` from `_1d_click_1d_view` and
  present it as Meta's view-through number.
- No `7d_view` / `28d_view`, and no `attribution_window` dimension.
- `facebook_ads_attribution_setting` is a dimension describing how the
  ad sets are configured (it can read `multiple`). It does not re-slice
  conversions.

### Comparing windows

One query, one metric per window:

```
query_data(
  accounts=[<DataSourceAccount>],
  metrics=["facebook_ads_spend",
           "facebook_ads_purchase_roas_purchase_1d_click_1d_view",
           "facebook_ads_purchase_roas_purchase_7d_click"],
  dimensions=["facebook_ads_campaign_name"],
  date_range={"preset": "last_30_days"}
)
```

### When the numbers disagree with Ads Manager

The usual cause is the window: Ads Manager shows the ad set's
configured window (the field with no suffix). Name the window you used,
show the unsuffixed field next to the windowed one, and offer to re-run
with theirs.
