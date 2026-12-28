# Campaign types

### Fingerprint first

Before answering questions about an account, run
`google_ads_campaign_name + google_ads_campaign_advertising_channel_type
+ google_ads_cost_micros + google_ads_conversions`. The channel types
that come back tell you which reports the account can even produce.

A new account is not Search-only by default. Always measure before
suggesting Search-only or PMax-only optimizations.

| Channel type | What works | What does NOT work |
|---|---|---|
| `SEARCH` | Everything: keywords, search terms, Quality Score, Search Impression Share, device, geography, demographics. | — |
| `PERFORMANCE_MAX` | Cost, conversions, asset groups, channel-level metrics from 2024, Search Impression Share (Search slot only). | No keyword reporting; no `search_term_view` rows; `ad_group_name` is not meaningful (PMax has asset groups, not ad groups). |
| `SHOPPING` | Product-level reporting (`shopping_performance_view`), feed metrics, cost, conversions. | Impression share is not segmentable by device for Shopping. |
| `DISPLAY` | Placements, audiences, topics, device, geography. | No search terms; no Quality Score. |
| `DEMAND_GEN` (replaced Discovery in 2023) | Placement-level reporting on YouTube/Gmail/Discover (since Sept 2025), audience signals, cost, conversions. | Search Impression Share returns 0 (DG does not use the Search auction). No exact-search-query data. |
| `VIDEO` (YouTube) | View metrics, view-through conversions, view rate, video quartiles. | CPC is much less meaningful; CTR is much lower by design. |
| `APP` (UAC / ACi / ACe) | Installs, in-app actions, cost per install. | No placement / keyword / device targeting control; very aggregated. |
| `LOCAL` | Store visits, call conversions, geography. | — |
| `HOTEL` | Reservation value, ADR. Hotel-specific views. | Niche; not common. |
| `SMART` | Basic metrics only — clicks, conversions, cost. | No granular targeting or breakdown reporting. |

### When the requested breakdown does not exist for their mix

Explain the limitation and offer the closest thing rather than
returning an empty table:

> "Your account is 100% Performance Max. PMax does not expose
> individual keywords — Google does not publish that data for PMax
> campaigns. I can show you asset-group performance and search themes
> instead. Want that?"

An empty result here is the account's shape, not a Porter failure. Say
which, so the user does not file it as a bug.

### Search Impression Share — when it applies

`google_ads_search_impression_share` and the `_budget_lost_*` /
`_rank_lost_*` family measure ONLY the Search auction. They:

* Return real values on `SEARCH` campaigns and on the Search-slot
  portion of `PERFORMANCE_MAX`.
* Return `0` on `DEMAND_GEN`, `DISPLAY`, `VIDEO` and `APP` — those do
  not compete in the Search auction. Reporting "your IS is 0%" there is
  technically true and operationally meaningless; explain instead.

Diagnosing a campaign that is losing impressions:

| Pattern | Diagnosis |
|---|---|
| High `search_budget_lost_impression_share`, low `*_rank_lost_*` | Budget-limited. Raising the daily budget should increase reach immediately. |
| Low `*_budget_lost_*`, high `search_rank_lost_impression_share` | Rank-limited (low bid, low Quality Score, weak assets). Budget will not help. |
| Both high | Mixed problem. Address rank first. |

For PMax, impression share reflects only the Search-slot impressions,
NOT the campaign's total reach across Display / YouTube / Gmail.
Reporting "your PMax cost $5k and your IS is 14%" without saying "IS is
only the Search slice" misleads the user. Always disclose that scope.

Product-level Shopping reporting has its own resource and its own trap —
`references/shopping-product-reporting.md`.
