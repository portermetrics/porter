# Error recovery

### TikTok error recovery

TikTok answers HTTP 200 with the verdict in `code` (`0` = success). Porter's gateway
turns a non-zero code into a real failure: `execute_action` returns `status: "error"`,
`error_type: connector_error`, and the message names **`TikTok code <n>`**, a **`reason`**
enum and — on a permission denial — the **missing app permission**. TikTok's own prose is
not relayed; the reason enum replaces it. A `status: "success"` with `data` is a real
success (the charge is only settled then).

| HTTP / TikTok code | reason | fix |
|---|---|---|
| 400 / `40001` | `ADVERTISER_NOT_FOUND` | the `advertiser_id` is not one of this connection's accounts — take it from `list_accounts(connector="tiktok-ads")` (`native_account_id`) |
| 400 / `40002` | `PROMOTION_TYPE_INVALID` | send `promotion_type` on `tiktok_ads.adgroup_create` (`WEBSITE`, `APP_*`, `LEAD_GENERATION`) — it is required |
| 400 / `40002` | `IDENTITY_NOT_SUPPORTED` | use `TT_USER`/`BC_AUTH_TT` or a Spark `tiktok_item_id`, not `CUSTOMIZED_USER` (see `references/identity-requirement.md`) |
| 400 / `40002` | `IDENTITY_BC_ID_MISMATCH` | a `BC_AUTH_TT` identity needs `identity_authorized_bc_id` (from `tiktok_ads.identity_list`) next to `identity_id` + `identity_type` |
| 400 / `40002` | `OBJECTIVE_MISMATCH` | optimization_goal / billing_event incompatible with the objective — align per `references/objective-optimization-billing.md` |
| 400 / `40002` | `BID_REQUIRED` | set `bid_type: BID_TYPE_NO_BID` (the default) or `BID_TYPE_CUSTOM` with a `bid_price` |
| 400 / `40002` | `BUDGET_INVALID` | whole currency units, above the minimum (see `references/budget-units.md`) |
| 400 / `40002` | `IMAGE_SIZE_UNSUPPORTED` | video below the minimum resolution or a cover that does not match it — use `tiktok_ads.video_suggest_cover` |
| 400 / `40002` | `VIDEO_UNPROCESSABLE` | invalid/unsupported source file; use a valid ≥720p video |
| 400 / `40002` | `NAME_DUPLICATE` | campaign/ad group names must be unique per account — add a suffix |
| 400 / `40002` | `LOCATION_NOT_PERMITTED` | "Your account doesn't have permission to target this location": the ad account (its country/contract) cannot target that region — pick a location from `tiktok_ads.region_list` for this advertiser (e.g. a Colombian account cannot target the US without a TikTok rep) |
| 400 / `40002` | `AUDIENCE_TOO_SMALL` | the lookalike's source audience has fewer than 1,000 matched people — pick a bigger source or wait for processing |
| 400 / `40002` | `PAYMENT_REQUIRED` | "Complete payment to continue": the ad account has no payment method / contract accepted in Ads Manager — nothing can be created (even paused) until the user completes billing setup in https://ads.tiktok.com; not fixable from Porter |
| 400 / `40914`, `40000` | `URL_FETCH_FAILED` | TikTok cannot fetch the `*_url` (hosts like Wikimedia answer 403 to TikTok's fetcher) — use a direct-download host, or upload the file itself (`references/asset-upload-and-cover.md`) |
| 429 / `40100` | `RATE_LIMITED` | wait a few seconds and retry the same call once |
| 401 / `40104`, `40105` | `TOKEN_INVALID` | Porter refreshes the token automatically; if it persists, reconnect with `connect_account(connector="tiktok-ads")` |
| 403 / `401xx` or `40001` "advertiser does not grant you /<endpoint> permission" | `PERMISSION_DENIED` + missing app permission | see below |

**403 with a missing app permission** (e.g. `Audience Management`, `Comment Management`,
`Ads Management`). The error carries `reauth_required: true`, `missing_permission` and a
`reauth_url` built by Porter. Two layers can be missing:
1. The *connection* was authorized before Porter asked for that permission → give the user
   the `reauth_url` (or `connect_account(connector="tiktok-ads")`), tell them which permission
   the new consent screen adds, and retry once after they reconnect.
2. Porter's *TikTok app* itself is not approved for that permission in the TikTok for
   Business developer portal → reconnecting cannot help. If the same 403 comes back after
   one reconnection, stop retrying and offer to report it with `report_bug`, naming the action and the
   permission (show the text and wait for a yes); tell the user the capability is pending TikTok's approval of Porter's app.

**Pending app approval — Audience Management and Creative Management.** In production these
two permissions are layer 2: Porter's TikTok app is waiting for them, so a 403 naming either
one comes back after every reconnection. Audience Management covers `tiktok_ads.audience_*`
(list, get, file upload, create, update, lookalike, delete); Creative Management covers
`tiktok_ads.identity_list` (and, by TikTok's permission tree, the image/video asset actions:
if one of those answers this 403, it is the same cause). When the 403 names one of
them, do NOT send the user to reconnect: tell them the capability is pending TikTok's
approval of Porter's app, offer the closest path that does not need it (e.g. interest or
region targeting instead of a custom audience), and offer to report it once with `report_bug`. Show the user the text and send it only if they agree.

Always keep `request_id` from the raw result when escalating to support.
