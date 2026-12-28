# Specialized reports

Each family below is essentially its own report. Mixing two of them
in one `query_data` call returns "cannot be combined".

| Field | Lives on | What it gives you |
|---|---|---|
| `google_ads_search_term` | `search_term_view` | The actual search query that matched. Only meaningful on Search campaigns. |
| `google_ads_keyword_info_text`, `google_ads_keyword_info_match_type` | `keyword_view` | Keyword performance + match type. Search only. **`google_ads_keyword` is NOT the keyword text** — it is a resource name that lives on `click_view` and drags a one-day filter. |
| `google_ads_historical_quality_score` | `keyword_view` ONLY | Quality Score (1-10). Hard restriction — see below. |
| `google_ads_asset_group_name`, `google_ads_asset_group_status` | `asset_group` ONLY | Performance Max asset-group detail. PMax campaigns only. |
| `google_ads_conversion_action_name`, `google_ads_conversion_action_category` | `*_conversions` tables | One row per conversion action attributed to the level. Combines with campaign/ad_group/ad labels and the conversion metrics only — not with cost, clicks or impressions (Google rejects the call). |
| `google_ads_search_impression_share` + the `*_budget_lost_*` / `*_rank_lost_*` family | Campaign and higher | Search-auction only — see `references/campaign-types.md`. |

### Quality Score — the restriction that surprises everyone

`google_ads_historical_quality_score` lives ONLY on `keyword_view`, and
that view exposes **no campaign or ad-group label column** in this
catalog. Combine it only with other `keyword_view` fields:

```
google_ads_keyword_info_text, google_ads_keyword_info_match_type,
google_ads_historical_quality_score, google_ads_cost_micros,
google_ads_clicks, google_ads_impressions, google_ads_conversions
```

**Do not add `google_ads_keyword` to that list.** It is the keyword's
resource name, it belongs to `click_view`, and including it makes the
call fail with either "cannot be combined" or "Queries including
ClickView must have a filter limiting the results to one day". The
keyword text is `google_ads_keyword_info_text`.

Adding `google_ads_campaign_name`, `google_ads_ad_group_name` or
`google_ads_ad_group_ad_ad_name` "for context" triggers "cannot be
combined". That the result has no campaign column is intentional.

For "Quality Score by keyword for campaign X", run one query of
`keyword + keyword_info_match_type + historical_quality_score` (with a
date filter, filtered on keyword text if needed) and present it as a
keyword-level table. If the user needs the campaign each keyword
belongs to, run a **second separate query** and join on keyword text.

Quality Score is a per-keyword rating on a 1-10 scale, not an additive
quantity — a total outside that range is an aggregation artifact, not
the account's score.

`search_term` is what the user typed, `keyword` is what you bid on —
different resources, so asking for both in one call fails.
`search_term_view` does not expose `device` as a segment either. Full
split rules: `references/field-combinations.md`.

### Asset groups (Performance Max)

`asset_group_name` / `asset_group_status` only return rows for PMax
campaigns. On an account with no PMax spend the query succeeds with
`total_rows: 0` — the account's shape, not a failure. Fingerprint the
channel types (`references/campaign-types.md`) before telling a user their
asset-group report is "broken".

### Conversion actions

`conversion_action_name` + `conversion_action_category` break the
conversion counters down by individual action — the query to run when
the user's own UI number disagrees with yours. They only take the
conversion metrics (`conversions`, `all_conversions` and their values):
Google does not split cost, clicks or impressions per conversion action,
so get spend from a second query by campaign. See
`references/conversions-and-roas.md`.

### Per-account custom fields

Two families exist per account and are NOT in the global
`list_fields(connector="google-ads")` catalog:

* `conversion_action_<resource_id>` — one per conversion action active
  in the account. Its value is the `all_conversions` count filtered to
  that single action. Use these when the user names a specific
  conversion ("Lead form submits", "Add to cart") instead of the
  generic `google_ads_conversions`.
* `lead_form_<sanitized_key>` — one per distinct lead-form submission
  field type seen in the account (email, phone, custom question, …).

Discover them with the account-scoped call:

```
list_fields(connector="google-ads", account_id=<id>)
```

The catalog is per account: two accounts in the same Porter company
have different lists. Always run it before composing a query that names
a conversion action.
