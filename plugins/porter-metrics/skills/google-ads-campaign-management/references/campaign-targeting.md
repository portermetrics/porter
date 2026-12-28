# Campaign targeting

### Targeting is NOT part of campaign_create

`google_ads.campaign_create` takes no geo, language or audience params — those are
separate **criterion** resources. A campaign created without them targets
**the whole world**, in every language, with no audience attached. It will look
finished in a `campaign_list` read and quietly waste the budget. Always do the steps
below before activating.

### 1. Resolve place names → geo target constants
`google_ads.geo_target_search` with `{location_names:['Miami, Florida','United Kingdom'],
country_code:'US'}`. It's account-independent — no `customer_id` needed.

Each suggestion carries `geo_target_constant.resource_name`, `.name`, `.country_code`,
`.target_type` and `.reach`. **Check `target_type` before using it**: a name like
"Washington" returns both a State and a City. Pass `country_code` whenever you search
city names — they repeat across countries.

You can also go the other way: `{geo_target_constants:['2840']}` confirms what an ID is.

### 2. Locations
`google_ads.campaign_criterion_create_locations` →
`{campaign:<rn>, geo_target_constants:['geoTargetConstants/2840','1023191']}`.

**Demand Gen (DEMAND_GEN) targets per ad group.** Google rejects campaign-level
location and language criteria on those campaigns — the error is an unparseable
`requestError: UNKNOWN` with trigger `OWNED_AND_OPERATED`. Use
`google_ads.adgroup_criterion_create_locations` →
`{ad_group:<rn>, geo_target_constants:[...]}` (same `negative: true` for exclusions, no
`bid_modifier`) on every ad group instead.

Pass **every** location in ONE call — each becomes its own criterion in a single atomic
mutate, so the whole list lands or none of it does. Bare IDs are qualified for you.

* Exclusions: same action with `negative: true`.
* Bid adjustments: `bid_modifier` (0.1–10.0, 1.0 = no change). **Cannot** be combined
  with `negative: true` — Google rejects it and so does the connector.
* Radius instead of a named place: `google_ads.campaign_criterion_create_proximity`
  with `{radius:25, radius_units:'MILES'}` plus either an address
  (`street_address`/`city_name`/`country_code`) or `latitude`/`longitude` in plain
  decimal degrees.

### 3. Languages
`google_ads.campaign_criterion_create_languages` →
`{campaign:<rn>, language_constants:['1000']}` — for Demand Gen,
`google_ads.adgroup_criterion_create_languages` → `{ad_group:<rn>, language_constants:['1000']}`. Common IDs: **1000** English,
**1003** Spanish, **1002** French, **1001** German, **1014** Portuguese. Resolve others
with `google_ads.language_list` (`conditions: "language_constant.code = 'es'"`).

Google has no excluded-language criterion — targeting a set implicitly excludes the rest.

### 4. Audiences — campaign level vs ad group level
Find them first: `google_ads.user_list_list` (remarketing lists; `size_for_display` /
`size_for_search` tell you whether a list is big enough to serve) and
`google_ads.audience_list` (the newer Audience resource).

* **Demand Gen and Display** → `google_ads.adgroup_criterion_create_audiences` with
  `{ad_group:<rn>, audiences:[<rn>...]}` or `user_lists:[...]`. A Demand Gen ad group
  with no audience criteria **will not serve**.
* **Search / campaign-wide** → `google_ads.campaign_criterion_create_audiences` with
  `{campaign:<rn>, user_lists:[...]}`.
* Exclusions: `negative: true` on either.

**Pick one level, not both.** Google rejects the same audience type on a campaign
and its ad groups simultaneously — `CANNOT_ATTACH_CRITERIA_AT_CAMPAIGN_AND_ADGROUP`,
with the campaign id in the error's `trigger`. If a campaign-level audience is already
attached, remove it with `google_ads.campaign_criterion_remove` before attaching at
ad group level. Hit live, and the error text does not spell out that the conflict is
with the *parent campaign*.

### 5. Verify before activating
`google_ads.campaign_criterion_list` (`conditions: "campaign.id = <id>"`) and
`google_ads.adgroup_criterion_list` read back what the campaign actually targets.

Two things that surprise every first reader (both confirmed live):

* **`display_name` is EMPTY for LOCATION criteria.** It works for LANGUAGE
  (`en`) and DEVICE (`Desktop`), but Google does not populate it for locations.
  To name a location, take its `campaign_criterion.location.geo_target_constant`
  and pass it back through `google_ads.geo_target_search` as
  `geo_target_constants` — that is the reverse lookup.
* **Every Search campaign lists three DEVICE criteria you never created**
  (Desktop / HighEndMobile / Tablet). Google injects them. Don't "clean them up",
  and don't count them when checking your own targeting landed.

Remove mistakes with `google_ads.campaign_criterion_remove` /
`google_ads.adgroup_criterion_remove` — both take a `resource_names` array.
