# Params ad set

### `facebook_ads.adset_create`

**Core**
| Param | Req. | Notes |
|---|---|---|
| `name`, `campaign_id` | yes | `campaign_id` immutable. |
| `optimization_goal` | yes | Immutable; must fit the objective — `references/objective-matrix.md`. |
| `billing_event` | yes | `IMPRESSIONS` (default). Immutable. |
| `destination_type` | per objective | `ON_AD` / `WEBSITE` / `INSTAGRAM_PROFILE` / omit — same matrix. |
| `daily_budget_amount` / `lifetime_budget_amount` | ABO | The user's number — `budgets` in the facebook-ads-campaign-editing skill. Lifetime needs `end_time`. |
| `bid_strategy` / `bid_value` | no | Porter defaults to `LOWEST_COST_WITHOUT_CAP`; `COST_CAP` / `LOWEST_COST_WITH_BID_CAP` need `bid_value` (money, the user's number). |
| `start_time` / `end_time` | no | ISO 8601; start not in the past. |
| `is_dynamic_creative` | no | Structural, fixed at create — `references/several-images-or-videos.md`. |
| `status` | no | send `PAUSED`; never create `ACTIVE`. |

**Targeting (flat; Porter nests it)**
- Geo, at least one: `targeting_countries` `["CO"]`; `targeting_cities`
  `[{key, radius?, distance_unit?}]` and `targeting_regions` `[{key}]` with keys from
  `facebook_ads.geolocation_search`; `targeting_zips` `[{"key": "US:90210"}]`. Never names
  instead of keys (1487079), never a country plus a place inside it (1487756).
- `targeting_age_min` / `targeting_age_max`: 18-65.
- `targeting_genders`: omit for everyone; `[1]` men, `[2]` women.
- `targeting_interests` `[{id}]` (ids from `facebook_ads.interest_search`, param `q`);
  `targeting_interests_narrow` is a second group AND-ed with the first.
- `targeting_behaviors` `[{id}]` (ids from `facebook_ads.targeting_browse`, `class=behaviors`) joins
  the interests' OR group; `targeting_behaviors_narrow` joins the AND group. A narrow group sent
  without `targeting_interests` / `targeting_behaviors` narrows nothing.
- `targeting_locales` `[23]`: integer keys from `facebook_ads.locale_search` (`q=Spanish`). Omit for
  every language.
- `targeting_custom_audiences` / `targeting_excluded_custom_audiences` `[{id}]` — must exist. The
  excluded audience is the ONLY exclusion: interest / behavior exclusions were removed in Meta v22
  (400 subcode 3858492) and are not params.

**Dayparting** — `adset_schedule` `[{start_minute, end_minute, days, timezone_type?}]`: minutes
from midnight in whole hours (0-1440, multiples of 60, start < end), days `0` Sunday … `6`
Saturday, the same `timezone_type` (`USER` default / `ADVERTISER`) on every block; with
`ADVERTISER` a block that includes Sunday cannot start at minute 0. Lifetime budget only
(`lifetime_budget_amount` + `end_time`; with `daily_budget_amount` it is rejected). Porter adds
`pacing_type: ["day_parting"]`; do not send another `pacing_type`.

**`targeting_advantage_audience`** — Porter sends `0` if omitted.
- `1` (Advantage+ audience) only when the brief asks for broad / Advantage audience AND
  `age_max` is 65 (or omitted) AND `special_ad_categories` is `["NONE"]`. Meta then treats
  interests and custom audiences as suggestions, not limits.
- Otherwise `0`. `1` with `age_max < 65` → subcode 1870189, not fixable after create: drop the
  age ceiling OR use `0`, chosen by the brief's intent. Retargeting and lookalike ad sets: `0`.
- Some sales / Advantage+ campaigns refuse `0` (subcode 1870197): see `error-codes` in the facebook-ads-troubleshooting skill.

**Placements** — `targeting_publisher_platforms` (`facebook`, `instagram`, `messenger`,
`audience_network`) + per-platform lists (`targeting_facebook_positions`: `feed`, `story`,
`facebook_reels`, `marketplace`, `right_hand_column`, `search`, `instream_video`,
`facebook_reels_overlay`, `groups_feed`; `targeting_instagram_positions`: `stream`, `story`,
`reels`, `explore`, `explore_home`, `profile_feed`, `ig_search`, `shop`, `profile_reels`;
`targeting_messenger_positions`, `targeting_audience_network_positions`),
`targeting_device_platforms` (`mobile`, `desktop`). A positions list needs its platform in
`targeting_publisher_platforms`. `explore_home` needs `explore` too (2490392); never send
`video_feeds`: the enum keeps it, Meta rejects it (2490562). Omit all for automatic placements.

**Promoted object** — `promoted_object_page_id` (LEADS, AWARENESS, ENGAGEMENT),
`promoted_object_pixel_id` + `promoted_object_custom_event_type` (`PURCHASE`, `ADD_TO_CART`,
`ADD_TO_WISHLIST`, `ADD_PAYMENT_INFO`, `INITIATED_CHECKOUT`, `LEAD`, `COMPLETE_REGISTRATION`,
`CONTACT`, `CONTENT_VIEW`, `SUBSCRIBE`, `START_TRIAL`, `SUBMIT_APPLICATION`, `SCHEDULE`, …) or
`promoted_object_custom_conversion_id`. The lead form never goes here. Catalog ads add
`promoted_object_product_set_id` (the set their ads show) next to the pixel and event — `references/catalog.md`.

**Frequency cap** — `frequency_cap_max` (e.g. 2), `frequency_cap_interval_days` (default 7).

**Attribution window** — `attribution_spec`: `[{"event_type": "CLICK_THROUGH", "window_days": 7},
{"event_type": "VIEW_THROUGH", "window_days": 1}]`. Events: `CLICK_THROUGH` (1 or 7 days),
`VIEW_THROUGH` (1), `ENGAGED_VIDEO_VIEW` (1). Meta does NOT allow changing it after the ad set exists
(subcode 1504040: a new ad set is the only fix), so if the user names a window, set it on create; in
`facebook_ads_build` it goes per ad set or in `defaults`. Omitted on `OFFSITE_CONVERSIONS` / `VALUE`
with a pixel or custom conversion, Porter sends Ads Manager's default, 7-day click + 1-day view.
Traffic goals (`LINK_CLICKS`, `LANDING_PAGE_VIEWS`) only accept 1-day click (subcode 1885501); on
other goals (reach, engagement, leads) no window has been verified, so leave it out there. In the
build, `"attribution_spec": []` on an ad set opts it out of `defaults.attribution_spec`.
