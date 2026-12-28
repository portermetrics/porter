# Examples

`query_data` splits fields in two: things you slice BY
(campaign, country, age, gender, region, date) go in `dimensions`;
things you MEASURE (amount spent, impressions, clicks, roas) go in
`metrics`.

**Those are categories, not field names — never pass them verbatim.**
The field id for Meta always carries the connector prefix:
`facebook_ads_spend`, `facebook_ads_impressions`,
`facebook_ads_campaign_name`. Bare `spend` and `impressions` do NOT
exist and `query_data` rejects them with "Unknown field(s) absent from
every loaded schema". The unprefixed names belong to Porter's
cross-connector catalog and are spelled differently there
(`amount_spent`, `ads_impressions`). Take every id from
`list_fields(connector="facebook-ads")`.

Filters are `{field, operator, value}` with the
operator enum `eq|neq|gt|gte|lt|lte|contains|ncontains|in|null|notnull`.
Porter infers `level` and the breakdown family from the names you
pass — you never send them.

**1 — spend by campaign last month**

```
query_data(
  accounts=["<account_id>"],
  metrics=["facebook_ads_spend"],
  dimensions=["facebook_ads_campaign_name"],
  date_range={"preset": "last_month"}
)
# level inferred by Porter = campaign. One insights call.
```

**2 — performance by country last 30 days**

```
query_data(
  accounts=[<DataSourceAccount>],
  metrics=["facebook_ads_spend", "facebook_ads_impressions", "facebook_ads_clicks"],
  dimensions=["facebook_ads_country_code"],
  date_range={"preset": "last_30_days"}
)
# breakdowns=country_code. For readable labels add country_name — same
# family, so it is a legal combination.
```

**3 — demographics (age + gender)**

```
query_data(
  accounts=[<DataSourceAccount>],
  metrics=["facebook_ads_spend"],
  dimensions=["facebook_ads_age", "facebook_ads_gender"],
  date_range={"preset": "last_30_days"}
)
# Legal inside Family 3. Adding country_code would be rejected — that is
# Family 4, and families never mix.
```

**4 — filter to high-spend campaigns**

```
query_data(
  accounts=[<DataSourceAccount>],
  metrics=["facebook_ads_spend"],
  dimensions=["facebook_ads_campaign_name"],
  date_range={"preset": "last_30_days"},
  filters=[{"field": "facebook_ads_spend", "operator": "gte", "value": "100"}]
)
# `value` is ALWAYS a string, even when comparing a metric: sending 100
# instead of "100" is a query_data validation error, not a filter.
# Operator from the enum; field names as list_fields returns them.
```

**5 — the user asks for something Facebook does not expose**

Do not silently substitute a different breakdown, and do not return an
empty table. Say what is missing, offer the closest thing, and wait:

```text
User: "show me my campaigns by city"

Response:
  "Facebook Ads does not expose a city-level breakdown. The closest
   available granularity is region (state / province). Should I run
   the report by region instead?"
```

If accepted:

```
query_data(
  accounts=[<DataSourceAccount>],
  metrics=["facebook_ads_spend"],
  dimensions=["facebook_ads_region"],
  date_range={"preset": "last_30_days"}
)
```

**6 — a window no preset covers**

```
query_data(
  accounts=[<DataSourceAccount>],
  metrics=["facebook_ads_spend"],
  dimensions=["facebook_ads_campaign_name"],
  date_range={"from": "2026-04-01", "to": "2026-06-30"}
)
# There is no last_quarter preset — use the explicit range. Comparing
# two windows is two queries, not one.
```
