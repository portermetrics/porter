# Objective matrix

### The verified rows — emit only these

| `objective` | `optimization_goal` | `billing_event` | `destination_type` | promoted object |
|---|---|---|---|---|
| `OUTCOME_AWARENESS` | `REACH` (default), `IMPRESSIONS`, `THRUPLAY` | `IMPRESSIONS` | omit | `page_id` |
| `OUTCOME_TRAFFIC` | `LINK_CLICKS` (default), `LANDING_PAGE_VIEWS` | `IMPRESSIONS` (or `LINK_CLICKS`) | `WEBSITE` | — |
| `OUTCOME_TRAFFIC` Instagram profile visits | `PROFILE_VISIT` | `IMPRESSIONS` | `INSTAGRAM_PROFILE` | — (Instagram placements only) |
| `OUTCOME_ENGAGEMENT` | `POST_ENGAGEMENT` (default), `PAGE_LIKES`, `THRUPLAY` | `IMPRESSIONS` | omit | `page_id` |
| `OUTCOME_LEADS` instant form | `LEAD_GENERATION` | `IMPRESSIONS` | `ON_AD` | `page_id` (form on the ad) |
| `OUTCOME_LEADS` website | `OFFSITE_CONVERSIONS` | `IMPRESSIONS` | `WEBSITE` | `pixel_id` + `custom_event_type: LEAD` |
| `OUTCOME_SALES` | `OFFSITE_CONVERSIONS` | `IMPRESSIONS` | `WEBSITE` | `pixel_id` + `custom_event_type: PURCHASE` (or `custom_conversion_id`) |
| `OUTCOME_APP_PROMOTION` | escalate — `not-supported` in the facebook-ads-troubleshooting skill | | | |

- `billing_event` enum: `IMPRESSIONS` (works with every row — the safe default), `LINK_CLICKS`,
  `POST_ENGAGEMENT`, `THRUPLAY`, `PAGE_LIKES`, `APP_INSTALLS`. A non-`IMPRESSIONS` value only
  pairs with its matching goal.
- `destination_type` values: `ON_AD`, `WEBSITE`, `APP`, `MESSENGER`, `WHATSAPP` (and
  `INSTAGRAM_PROFILE` with goal `PROFILE_VISIT`). `INSTANT_FORMS` does not exist.
- Porter no longer whitelists `optimization_goal` / `destination_type`: Meta judges the pair and
  names both when it refuses. Goals outside the table (`VALUE`, `QUALITY_LEAD`,
  `CONVERSATIONS`, `APP_INSTALLS` as a goal) are unverified here — do not plan them.
- LEADS instant form: the Page must have accepted Meta's Lead Gen terms once (Business Manager).
- Website leads need a pixel with LEAD history, or delivery underperforms.
