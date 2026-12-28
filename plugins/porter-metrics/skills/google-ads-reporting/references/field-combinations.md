# Field combinations

`query_data` is one request for one field set. Porter picks the
table(s) that can satisfy it; if no combination covers every field:

```
The selected fields cannot be combined. Please try a different
combination of fields.
```

That error is deterministic. Split the brief into subsets that the
lists below say can live together, and run one call per subset.

### Works — one `query_data` call each

* `campaign_name + clicks + impressions + cost_micros + conversions + conversions_value`
* `campaign_name + campaign_advertising_channel_type + cost_micros + conversions` (campaign type fingerprint)
* `campaign_name + device + cost_micros + clicks + conversions`
* `campaign_name + search_impression_share + search_budget_lost_impression_share + search_rank_lost_impression_share + cost_micros`
* `campaign_name + conversion_action_name + conversion_action_category + conversions + all_conversions + conversions_value`
* `campaign_name + asset_group_name + asset_group_status + cost_micros + conversions + conversions_value` (PMax only)
* `search_term + keyword_info_match_type + cost_micros + clicks + conversions` (search_term_view)
* `keyword + keyword_info_match_type + historical_quality_score + cost_micros + clicks` (keyword_view, Search only)
* `geo_target_country + geo_target_region + geo_target_city + cost_micros + clicks + conversions` (geographic_view)
* `year_month + campaign_advertising_channel_type + cost_micros + conversions + clicks + impressions` (month-over-month by campaign type)
* `date + campaign_name + cost_micros + clicks + conversions` (daily trend)

### Fails — returns "cannot be combined"

| Combination | Why | Do this instead |
|---|---|---|
| `age + gender + …` | `age` is on `age_view`, `gender` on `gender_view`. | Two queries, one per dimension. |
| `historical_quality_score + campaign_name` (or `ad_group_name`, or `ad_group_ad_ad_name`) | Quality Score lives only on `keyword_view`, which has no campaign/ad-group label column in this catalog. | Query `keyword + keyword_info_match_type + historical_quality_score`; if the campaign is genuinely needed, a second query joined on keyword text. |
| `search_term + keyword + …` | Different views (`search_term_view` vs `keyword_view`). | Two queries. |
| `asset_group_name + search_term` | Different resources. | Two queries. |
| `device + age + gender` | Device is one breakdown, demographics are two more; nothing combines all three. | One query per breakdown. |
| `search_term + device` | `search_term_view` does not expose `device` as a segment in this catalog. | Drop `device`, or get device from a campaign-level query. |
| `conversion_action_name + cost_micros` (or `clicks`, `impressions`, any cost ratio; same for `conversion_action_category`) | Conversion segments only take conversion metrics. Google rejects it ("unsupported metric"), and Porter shows it as a generic connector error. | One query with the conversion action + conversion metrics, one with cost by campaign. |

### The rule behind the lists

Breakdowns are single-dimension: one breakdown per query, combined with
labels and the everyday metrics. Specialized resources
(`search_term_view`, `keyword_view`, `asset_group`) are self-contained —
they mix with metrics but not with each other and not with other
breakdowns.

When splitting changes what the user asked for, say so before running:

> "I'll run two queries — one for keywords with Quality Score, one for
> campaign-level spend — because Google exposes them on separate
> reports. OK?"

Then run. Do not silently drop a field the user asked for, and do not
retry the rejected combination hoping it passes.
