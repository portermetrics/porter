# Params campaign

### `facebook_ads.campaign_create`

`execute_action(action="facebook_ads.campaign_create", account_id=<ref>, params={...})` — params are
flat; the account comes from the ref.

| Param | Req. | Values / default | Notes |
|---|---|---|---|
| `name` | yes | — | |
| `objective` | yes | `OUTCOME_AWARENESS` · `OUTCOME_TRAFFIC` · `OUTCOME_ENGAGEMENT` · `OUTCOME_LEADS` · `OUTCOME_APP_PROMOTION` · `OUTCOME_SALES` | Immutable. App promotion: see boundaries. |
| `special_ad_categories` | yes | array; `["NONE"]` when none applies | the `facebook-ads-special-categories` skill. Never `[]`. |
| `special_ad_category_country` | with a category | ISO codes, e.g. `["CO"]` | Every country the ad sets target. Required unless `["NONE"]`. |
| `status` | no | send `PAUSED` | Never create `ACTIVE`: going live is a separate `campaign_update` after its own yes. |
| `daily_budget_amount` / `lifetime_budget_amount` | CBO only | the user's number | `budgets` in the facebook-ads-campaign-editing skill. |
| `is_campaign_budget_optimization` | no | `false` | `true` = CBO. |
| `is_adset_budget_sharing_enabled` | always send | `false` | Meta requires it; Porter fills `false` if missing. Never `true` with a campaign budget (4834002). |
| `confirm_large_budget` | no | — | Only after the user confirms an unusually large budget. |
| `bid_strategy` | no | `LOWEST_COST_WITHOUT_CAP` (Porter fills it) · `COST_CAP` · `LOWEST_COST_WITH_BID_CAP` · `LOWEST_COST_WITH_MIN_ROAS` (do not plan it: the ROAS floor is not exposed, boundary 5 of `not-supported` in the facebook-ads-troubleshooting skill) — always Meta's full names (the only ones `campaign_update` accepts) | Anything but the default needs `bid_value` on every ad set. |
| `buying_type` | no | `AUCTION` · `RESERVED` | Immutable. |
| `smart_promotion_type` | no | `SMART_APP_PROMOTION` | Advantage+ App only. |

Response: `{body: {id}}` — only the id. `special_ad_categories: ["NONE"]` reads back as `[]`;
that is cosmetic.
