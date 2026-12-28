# Edit and delete

### Verbs (changes to the client's existing objects need an explicit yes)

| Object | Update | Delete |
|---|---|---|
| Campaign | `facebook_ads.campaign_update` `{campaign_id, …}` | `facebook_ads.campaign_delete` `{campaign_id}` |
| Ad set | `facebook_ads.adset_update` `{adset_id, …}` | `facebook_ads.adset_delete` `{adset_id}` |
| Ad | `facebook_ads.ad_update` `{ad_id, …}` | `facebook_ads.ad_delete` `{ad_id}` |
| Lead form | `facebook_ads.leadform_update` (`name`, `status` `ACTIVE`/`ARCHIVED`, `tracking_parameters`, `block_for_native_devices`; `leadform_update` also takes `page_id`, the Page that owns the form, so Porter can resolve that Page's token) | none — archive it (one-way) |

There is no `object_delete`; reads go through `facebook_ads.object_read` (`references/find-existing.md`).

**What updates accept:** campaign — `name`, `status` (`PAUSED`, `ACTIVE`, `ARCHIVED`, `DELETED`),
budget amounts, `bid_strategy` (Meta's four full names only: `LOWEST_COST_WITHOUT_CAP`,
`COST_CAP`, `LOWEST_COST_WITH_BID_CAP`, `LOWEST_COST_WITH_MIN_ROAS`), `special_ad_categories`, CBO
flags. Ad set — `name`, `status`, budget amounts, `bid_strategy`, `bid_value`, `destination_type`,
dates, every flat targeting / promoted-object / frequency param. Ad — `name`, `status`, the flat
creative params. Budgets on updates follow `references/budgets.md`.

### Frozen after create — change = delete + recreate

| Object | Frozen |
|---|---|
| Campaign | `objective`, `buying_type` |
| Ad set | `campaign_id`, `billing_event`, `optimization_goal` |
| Ad | `adset_id`; a structural creative change (image → video, carousel layout) is safer as delete + create |
| Custom audience | `subtype`, `customer_file_source` |
| Lead form | questions, privacy and follow-up URLs, thank-you fields, `is_optimized_for_quality` — create a new form with a new name |

A recreated object starts with no history.

**Stopping** — prefer `status: "PAUSED"`: it keeps history and learning; deletion is
irreversible. **Teardown order** — ads, then ad sets, then the campaign. `DELETED` and `ARCHIVED`
are one-way.
