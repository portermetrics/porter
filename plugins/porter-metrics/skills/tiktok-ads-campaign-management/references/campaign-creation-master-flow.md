# Campaign creation master flow

### Master flow — TikTok Ads campaign end-to-end

Every write runs through `execute_action(action="tiktok_ads.<verb>", account_id=<ref>, params={...})`.
Discover the exact action + params_schema with
`list_actions(task="create a TikTok Ads campaign", connector="tiktok-ads")`.
Every create action defaults to `operation_status: "DISABLE"` (paused) for safety —
activate at the end.

```
advertiser discovery → identity (authorized TikTok account) → [video|image upload + suggest_cover]
   → tiktok_ads.campaign_create → tiktok_ads.adgroup_create → tiktok_ads.ad_create → status_update(ENABLE)
```

**0. Discover identifiers**
- The advertiser account: `list_accounts(connector="tiktok-ads")` → a signed
  `account_id` ref plus the numeric `advertiser_id` (e.g. `1234567890`).
  Confirm it with `tiktok_ads.advertiser_info` — that also returns `currency`
  (drives budget) and `timezone`.
- `identity_id` + `identity_type`: REQUIRED for every standard in-feed ad. Get one
  from `tiktok_ads.identity_list`. See `references/identity-requirement.md` — custom
  identities are no longer accepted; you need an authorized TikTok account or a
  Spark post.
- For a website objective have the destination `landing_page_url`. For conversions
  have a `pixel_id` + `optimization_event`. The pixel id `adgroup_create` wants is
  the NUMERIC `pixel_id`, not the alphanumeric code Events Manager shows
  (`<PIXEL_CODE>`): resolve it with `tiktok_ads.pixel_list` (pass the
  code as `code`) before creating the ad group.
- You do NOT pass source_user_id or company_id — `execute_action` resolves identity
  from the signed `account_id` ref. Pass `account_id=<ref>` plus the business params.

**1. (video ads) Upload the creative and pick a cover**
- `tiktok_ads.video_upload` with `{video_url, upload_type:"UPLOAD_BY_URL"}` →
  response `data[0].video_id`. The URL must be publicly fetchable by TikTok
  (some hosts fail with `40914`). See `references/asset-upload-and-cover.md`.
- `tiktok_ads.video_suggest_cover` with `{video_id}` → pick an `id` from the list to
  use as `image_ids` (the cover is required for `SINGLE_VIDEO`).

**2. Create the campaign** — `action="tiktok_ads.campaign_create"`

```json
{
  "action": "tiktok_ads.campaign_create",
  "account_id": "<ref from list_accounts>",
  "params": {
    "campaign_name": "<name>",
    "objective_type": "TRAFFIC",
    "budget_mode": "BUDGET_MODE_INFINITE",
    "operation_status": "DISABLE"
  }
}
```

`objective_type` is immutable post-create. Use `BUDGET_MODE_INFINITE` here when budget
lives on the ad group (ABO, the default); for CBO set `budget_optimize_on: true` + a
campaign `budget`. Response carries `data.campaign_id`.

**3. Create the ad group** — `action="tiktok_ads.adgroup_create"` (one per audience)

Required: `campaign_id`, `adgroup_name`, **`promotion_type`**, `budget`, `budget_mode`,
`schedule_type`, `optimization_goal`, `billing_event`.
`promotion_type` (e.g. `WEBSITE`) is mandatory — TikTok rejects the call without it.
Under a `LEAD_GENERATION` campaign it is `LEAD_GENERATION` (never `WEBSITE`), plus
`promotion_target_type`: `EXTERNAL_WEBSITE` (form on the advertiser's site) or
`INSTANT_PAGE` (TikTok instant form).
`optimization_goal`/`billing_event` must match the objective (see
`references/objective-optimization-billing.md`). Budget is a whole-currency number, NO x100,
min ~$20/day for an ad group (see `references/budget-units.md`). Response: `data.adgroup_id`.

**4. Create the ad** — `action="tiktok_ads.ad_create"`

Pass FLAT creative params; Porter wraps them into the `creatives[]` array. For
`SINGLE_VIDEO`: `ad_name`, `video_id`, `image_ids` (cover), `identity_id` +
`identity_type`, `ad_text`, `call_to_action`, `landing_page_url`, `display_name`.
Response: `data.ad_ids` (an ARRAY). See `references/schema-ad-create.md`.

**4a. Editing an ad** — `tiktok_ads.ad_update` is a full replace, not a patch (verified
live 2026-09-14): TikTok demands the whole creative again — `ad_format`, `video_id` /
`image_ids`, `identity_id` + `identity_type` (+ `identity_authorized_bc_id` for BC
identities), `landing_page_url`, `display_name` — and answers 40002 "creatives.0.identity_id
is required" / "Missing required field(s): ad_format" otherwise. Read the ad with
`tiktok_ads.ad_get` first and resend every field with the ones you change.

**4b. Confirm what TikTok stored** — `tiktok_ads.campaign_get` / `tiktok_ads.adgroup_get` /
`tiktok_ads.ad_get` with the id from the create response return the entity (name,
status, budget, targeting) in `data.list[0]`. Use them instead of a filtered list.

**5. Activate** — it spends money: show the total budget and wait for a yes of its own, then flip status with `tiktok_ads.campaign_status_update` /
`tiktok_ads.adgroup_status_update` / `tiktok_ads.ad_status_update`,
`operation_status: "ENABLE"`. To delete, use the same actions with
`operation_status: "DELETE"` (there is no separate delete endpoint).
