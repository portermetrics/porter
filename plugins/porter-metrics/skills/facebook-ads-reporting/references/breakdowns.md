# Breakdowns

**All five rules are enforced by Porter, not the MCP.** They are not
visible in the tool schema, and `list_fields(connector="facebook-ads")`
returns field names without them. Applying them at planning time avoids
a round-trip to a tap that rejects the request.

### Which layer enforces what

Knowing which layer rejected you tells you what to change:

- **The MCP** (`query_data`) enforces the input schema: the 7 `preset`
  values, the filter-operator enum
  (`eq|neq|gt|gte|lt|lte|contains|ncontains|in|null|notnull`), and the
  shape of `accounts` / `metrics` / `dimensions` / `filters`. It knows
  NOTHING about field combinations.
- **Porter** enforces the rules below
  (`FbValidateRequest`, `FbValidateActionTypeRequest`), infers `level`
  and the insights-vs-unique routing, and applies output transforms.
- **Facebook** enforces its own runtime caps: ~37 months retention,
  per-request volume limits, and the same combinations Porter
  pre-validates.

### Rule 1 — Regular dimensions mix with anything

Dimensions whose category is `field` or `*_dimension` —
`campaign_name`, `adset_name`, `ad_name`, `account_name`, `date`,
`week`, `month` — combine with any breakdown and with each other. The
validator only inspects breakdowns.

### Rule 2 — The 17 breakdown families are mutually exclusive

A query may include breakdowns from **one** family, never two.

```
1.  Placement       publisher_platform, platform_position,
                    impression_device, impression_device_icon_url
2.  Image asset     image_asset_id, image_asset_hash,
                    image_asset_name, image_asset_url
3.  Demographics    age, gender, gender_icon_url
4.  Country         country_code, country_name, country_icon_url
5.  CTA asset       call_to_action_asset_id, call_to_action_asset_name
6.  Description     description_asset_id, description_asset_text
7.  Link asset      link_url_asset_id, link_url_asset_website_url
8.  Title asset     title_asset_id, title_asset_text
9.  Body asset      body_asset_id, body_asset_text
10. Format asset    ad_format_asset
11. DMA             dma  (RETIRED by Meta: fails the whole query;
                    use region, a different geography)
12. Hour (adv TZ)   hourly_stats_aggregated_by_advertiser_time_zone
13. Hour (aud TZ)   hourly_stats_aggregated_by_audience_time_zone
14. Product         product_id
15. Region          region
16. Device          device_platform
17. Video asset     video_asset
```

Invalid example: `["age", "country_code"]` — Demographics + Country.
Porter answers: *"The breakdown Age must be combined as follow: Groups
of 1: (Age) Groups of 2: (Age,Gender)…"*. Run two queries instead.

### Rule 3 — Inside a family, only declared subsets are legal

```
country_code:
  [country_code]
  [country_code, country_name]
  [country_code, country_icon_url]
  [country_code, country_name, country_icon_url]

age (Demographics):
  [age]
  [age, gender]
  [age, gender, gender_icon_url]

publisher_platform (Placement):
  [publisher_platform]
  [publisher_platform, platform_position]
  [publisher_platform, impression_device]
  [publisher_platform, platform_position, impression_device]
  [publisher_platform, platform_position, impression_device,
   impression_device_icon_url]
```

Singleton families — region, dma, device_platform, product_id,
ad_format_asset, `hourly_*`, video_asset — accept the single breakdown
alone and nothing else from their family.

### Rule 4 — `action_type` and `action_type_value` are exclusive

Fixed in Porter: these two combine with each other and with
nothing else. Porter answers: *"The Action Type and Action Type Value
fields can only be combined with each other, they cannot be combined
with any other dimension or metric"*.

"Action types broken down by campaign" is therefore two queries.

### Rule 5 — Regular metrics vs unique metrics

Porter routes to a different Facebook endpoint depending on the metric
names. A field routes to **unique-insights** when its name contains
`unique`, `reach` or `frequency`; everything else routes to **regular
insights**.

| Regular metrics | Unique metrics |
|---|---|
| `spend`, `impressions`, `clicks`, `cpm`, `cpc`, `ctr`, `lead`, `purchase`, action counts | `reach`, `frequency`, `full_view_reach`, `unique_clicks`, `unique_ctr`, `unique_action_*`, `cost_per_unique_*` |
| Per-impression / per-action grain | Deduplicated per user |
| Volume and cost questions | Reach, frequency, unique-user questions |

Mixing both kinds in one query IS allowed — Porter issues both
requests and merges client-side, at roughly double the latency.

Cues from the user: "reach" / "alcance" / "unique users" / "frequency"
/ "unique clicks" mean unique metrics; "impressions", "clicks",
"spend", "CPM", "CPC" mean regular ones.
