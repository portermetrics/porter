# Manual setup and ad sets

**Building a NEW campaign with `facebook_ads_build.campaign_preview`? None of these reads are yours:**
send names (cities + country, interests in English as Meta names them) and the preview resolves them.

**0. Discovery — only the reads the brief needs, all BEFORE the plan, in ONE parallel batch**

| You need | Call (via `execute_action`) | Notes |
|---|---|---|
| account ref + currency | `list_accounts(connector="facebook-ads")` | The ref goes in `account_id`. Budgets in the plan are in the account currency: the row, or the account read below (`currency`). Show it; never use it to convert budgets. |
| `page_id` (every ad; promoted object for LEADS / AWARENESS / ENGAGEMENT) | `facebook_ads.object_read` `{object_id:"act_<id>", fields:"currency,business{id,name,owned_pages{id,name}},ads.limit(5){creative{object_story_spec{page_id}}}"}`, next to `facebook_ads.page_list` | `page_list` misses Pages reached only through Business Manager (agencies). Candidates: `business.owned_pages` and `ads[].creative.object_story_spec.page_id`; `page_list` rows only if those are empty. NEVER `client_pages`: those are the agency's clients' Pages. One candidate → use it and name it in the plan; several → list them in the plan to pick; none → ask. If the read errors: `facebook_ads.ad_list` `{parent_id:"act_<id>", fields:"id,name,creative{object_story_spec}", limit:10}`. |
| `pixel_id` (SALES, website leads) | `facebook_ads.pixel_list` | |
| city / region keys | `facebook_ads.geolocation_search` `{q:"Medellín", location_types:"city"}` | `location_types` is a CSV **string** (`"city,region"`), never an array (that filter is ignored: "Bogota" → Bogota, Tennessee); check `country_code`. Leave `type` out (its only value is `adgeolocation`). One call per place. |
| interest ids | `facebook_ads.interest_search` `{q:"restaurants"}` | The param is `q`, not `query`. |
| a form to reuse | `facebook_ads.leadform_list` `{page_id}` | |
| retargeting / seed audiences | `facebook_ads.customaudience_list` | |

Look for the Page ONLY in the plan's ad account. Never call `page_list` / `ad_list` /
`object_read` on another ad account, not even to read; never `query_data`; never hunt through
`campaign_list` / `adset_list`. If this account shows no Page, ask.

**1. Lead form (LEADS instant form only).** Reuse a same-name form from `leadform_list`; otherwise
`facebook_ads.leadform_create` with `{page_id, name, questions, privacy_policy_url,
follow_up_action_url}`. One form serves every ad set. Rules: `references/params-lead-form.md`.

**2. Campaign** — `facebook_ads.campaign_create`:

```json
{"name": "<name>", "objective": "OUTCOME_LEADS", "special_ad_categories": ["NONE"],
 "is_adset_budget_sharing_enabled": false, "status": "PAUSED"}
```

- `special_ad_categories` is required: `["NONE"]`, never `[]`.
- Budget mode: ABO (default) puts `daily_budget_amount` on each ad set; CBO puts it here with
  `is_campaign_budget_optimization: true`. Rules: `budgets` in the facebook-ads-campaign-editing skill.
- `objective` and `buying_type` are immutable. Capture `body.id`.

**3. Ad sets — one per audience segment, created serially**

For each segment: `facebook_ads.adset_create`, then its ad(s), before the next segment.

```
params={campaign_id, name, optimization_goal, billing_event:"IMPRESSIONS", destination_type?,
        daily_budget_amount (ABO), targeting_*, promoted_object_*}
```

| Objective | `destination_type` | `optimization_goal` | promoted object |
|---|---|---|---|
| LEADS (instant form) | `ON_AD` | `LEAD_GENERATION` | `promoted_object_page_id` — the FORM goes on the ad |
| SALES | `WEBSITE` | `OFFSITE_CONVERSIONS` | `promoted_object_pixel_id` + `promoted_object_custom_event_type` |
| TRAFFIC | `WEBSITE` | `LINK_CLICKS` / `LANDING_PAGE_VIEWS` | — |
| AWARENESS / ENGAGEMENT | omit | see the matrix | `promoted_object_page_id` |

- Never `promoted_object_lead_gen_form_id` on the ad set — Meta answers `#100 Invalid keys
  "lead_gen_form_id"`; the form binds on `ad_create` (`lead_gen_form_id`).
- Targeting is flat and needs ≥1 geo: `targeting_countries` (ISO-2) or
  `targeting_cities` / `targeting_regions` with keys from step 0. Never a country plus a city
  inside it (1487756). Ages, genders, Advantage audience, placements: `references/params-ad-set.md`.
- Retargeting / lookalike segments: create the audience first
  (`facebook_ads.customaudience_create`, `facebook_ads.lookalike_create`), then
  `targeting_custom_audiences: [{"id": "<id>"}]`.
- Bidding: omit `bid_strategy` (Porter sends `LOWEST_COST_WITHOUT_CAP`); `COST_CAP` /
  `LOWEST_COST_WITH_BID_CAP` also need `bid_value`.
- Capture the ad set id. Continue with `references/manual-ads-and-launch.md`.
