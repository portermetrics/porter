# Lookalikes

### `facebook_ads.lookalike_create`

```
execute_action(action="facebook_ads.lookalike_create", account_id=<ref>,
  params={"name": "Lookalike 1% — buyers", "origin_audience_id": "<seed id>",
          "country": "CO", "ratio": 0.01, "type": "similarity"})
```

| Param | Req. | Notes |
|---|---|---|
| `name`, `origin_audience_id` | yes | The seed is an existing CUSTOM audience. |
| `country` **or** `location_countries` | one of them | ISO-2 (`"CO"`) or a list (`["US","CA"]`); never both. Without it: error 2654, nothing created. |
| `ratio` | no (0.01) | 1 % = `0.01`, max `0.20`. Smaller = more similar, smaller audience. |
| `type` | no | `similarity` (quality) or `reach` (size; pair with 0.03-0.10). `custom_ratio` only for a value-based seed: it travels WITH `ratio`. |
| `excluded_countries`, `allow_international_seeds`, `is_financial_service` | no | |

Porter sets `subtype=LOOKALIKE` and builds `lookalike_spec`; do not pass them.

**Order:** seed first — `facebook_ads.customaudience_create` (customer list) +
`facebook_ads.customaudience_add_users` (the CSV), or an existing one from
`facebook_ads.customaudience_list` — then the lookalike, then an ad set with
`targeting_custom_audiences: [{"id": "<lookalike id>"}]` and `targeting_advantage_audience: 0`
(with `1` Meta treats it as a suggestion and expands past it).

### Value-based seed (customers weighted by what they are worth)

1. `facebook_ads.customaudience_create` with `is_value_based: true` (customer list only; fixed at create).
2. `facebook_ads.customaudience_add_users` with a `LOOKALIKE_VALUE` column next to `EMAIL` / `PHONE` /
   `EXTERN_ID`: a plain non-negative number on EVERY row, one currency for all (e.g. lifetime value in USD,
   `0` for none). Porter sends it unhashed.
3. `facebook_ads.customaudience_get` until `operation_status.code` is `200`.
4. `facebook_ads.lookalike_create` with `type: "custom_ratio"`, `ratio` and the location. The seed needs at
   least 100 matched people.

If create answers 200 / 1870092, the ad account has not accepted Meta's value-based terms: give the user
the link in the error (`https://www.facebook.com/customaudiences/value_based/tos/?act=<account number>`).
Only a person with access to the account can accept; then retry.

To refresh the list later, `facebook_ads.customaudience_replace_users` swaps ALL its users for the new CSV
(Meta keeps no copy of the old list — confirm with the user). The audience must be idle: 2650 / 1870145
means it is still updating; wait for `operation_status.code` 200 and retry.
