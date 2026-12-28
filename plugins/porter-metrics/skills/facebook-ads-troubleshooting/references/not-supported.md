# Not supported

### Not buildable through this connector — say so in the plan

1. **App installs** (`OUTCOME_APP_PROMOTION`): no promoted object for the app (application id /
   store URL) is exposed on `facebook_ads.adset_create`, so the ad set cannot point at an app.
   Offer another objective or Ads Manager.
2. **NEW conversation-optimised Click-to-WhatsApp / Messenger ad sets**: `destination_type`
   `WHATSAPP` / `MESSENGER` exist, but creating a new conversations ad set has not been verified
   through Porter, so tell the user rather than promise it. Ads INSIDE an existing conversations
   ad set ARE supported: `facebook_ads.ad_duplicate` copies an existing ad with its button and
   welcome message, or `facebook_ads.ad_create` with `cta_type` `WHATSAPP_MESSAGE` /
   `MESSAGE_PAGE` (`buttons` in the facebook-ads-campaign-builder skill). A TRAFFIC ad set that sends clicks to WhatsApp
   (`LINK_CLICKS`) is buildable too.
3. Not params: `spend_cap`. **Excluding an interest or a behavior does not exist** — Meta removed
   detailed-targeting exclusions in Marketing API v22 and answers 400 subcode 3858492, so no
   action offers them. The only exclusion left is a custom audience:
   `targeting_excluded_custom_audiences` (build an audience of the group, then exclude it).
4. **Advantage+ Shopping (ASC)**: Meta removed ASC creation from the API (subcode 2490568). Ads
   Manager only.
5. **ROAS bidding**: `bid_value` is converted as money (it becomes `bid_amount`); a ROAS floor
   is not exposed, so do not promise `LOWEST_COST_WITH_MIN_ROAS` campaigns.
6. **Online gambling** (betting, casinos, real-money games): no campaign in this category has
   been verified through Porter. STOP and escalate — never fall back to `["NONE"]`. Financial
   products ARE supported: the `facebook-ads-special-categories` skill.

### Supported — do NOT escalate these

- Catalog ads (dynamic product ads / Advantage+ catalog ads), a cover card in front of the products,
  and duplicating them with `facebook_ads.ad_duplicate`: `catalog` in the facebook-ads-campaign-builder skill. The one-call build has
  no catalog, so they go through the single actions.
- Placements (`targeting_publisher_platforms`, `targeting_*_positions`, `targeting_device_platforms`).
- Interest AND-narrowing: `targeting_interests_narrow` next to `targeting_interests`.
- Behaviors: `targeting_behaviors` (OR-ed with the interests) and `targeting_behaviors_narrow`
  (AND-ed, like `targeting_interests_narrow`), ids from `facebook_ads.targeting_browse`
  (`class=behaviors`; `class=interests` lists the broad interest categories). A narrow group only
  narrows when the same call also sends `targeting_interests` or `targeting_behaviors`.
- Language targeting: `targeting_locales` `[23]`, integer keys from `facebook_ads.locale_search`
  (`q=Spanish` → 23 Spanish, 7 Spanish (Spain), 1002 Spanish (All)).
- Dayparting: `adset_schedule` `[{start_minute, end_minute, days}]` on `adset_create` /
  `adset_update` (Porter adds `pacing_type: ["day_parting"]`). Only with a **lifetime** budget
  (`daily_budget_amount` is rejected), whole hours (minutes in multiples of 60, 0-1440), days
  `0` = Sunday … `6` = Saturday, one `timezone_type` (`USER` / `ADVERTISER`) for every block.
- Custom audiences, included or excluded (`targeting_custom_audiences`,
  `targeting_excluded_custom_audiences`).
- Audience creation: customer list = `facebook_ads.customaudience_create` +
  `facebook_ads.customaudience_add_users` (CSV); website / pixel retargeting =
  `facebook_ads.customaudience_create` with `subtype=WEBSITE` + `pixel_id` + `retention_days` +
  `rule_url_contains` or `rule_event` (reuse one from `facebook_ads.customaudience_list` if it
  exists); lookalikes: `get_knowledge`, "lookalikes", which also covers the value-based customer list
  (`is_value_based` + a `LOOKALIKE_VALUE` column) and its `custom_ratio` lookalike.
- Dynamic creative, carousel, several videos, per-placement assets: `several-images-or-videos` in the facebook-ads-campaign-builder skill.
- Custom conversions.
- Promoting (boosting) an EXISTING post with its likes and comments, Instagram-only posts and Reels
  included: `facebook_ads.ad_create` with `object_story_id` (Facebook post) or
  `source_instagram_media_id` + `page_id` + `instagram_user_id` (Instagram post) —
  `params-ad` in the facebook-ads-campaign-builder skill.

A missing capability is not a missing datum. Check the action's `params_schema` before saying
"not supported" — the `list_actions` summary omits optional params, so never reason from a
param count.
