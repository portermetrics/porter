# Campaign creation master flow

### Master flow — Google Ads campaign end-to-end

Every write is one `execute_action` call:
`execute_action(action="google_ads.<verb>", account_id=<ref>, params={customer_id, ...})`.
Discover the exact action + its `params_schema` with
`list_actions(task="create a google ads campaign", connector="google-ads")`.

**A 5xx on a write is neither done nor failed.** After a 503/500 on a
`google_ads.*` create (e.g. `google_ads.keyword_create`) Porter does NOT retry
it: a Google Ads mutation is not idempotent. Read back (`google_ads.*_list`)
to see what was applied, create only what is missing, and tell the user —
never assume it landed, never drop it silently.

**Identity is automatic.** Pass ONLY `account_id` — the signed account ref from
`list_accounts` — plus the business params in `params`. Never pass
`source_user_id` / `company_id` by hand; `execute_action` resolves identity from
the ref. The `customer_id` (the Google Ads account,
digits only, no dashes) is a business param inside `params`; the
`login-customer-id` header is only needed when operating a client account under a
manager (MCC).

```
discover account → google_ads.budget_create → google_ads.campaign_create → google_ads.adgroup_create → [keywords | criteria | listing groups] → assets → google_ads.ad_create → activate
```

**0. Discover the account.** Never invent a customer_id. Call
`list_accounts(connector="google-ads")` and use the numeric id of the
target account. `list_accounts(connector="google-ads")` /
`read_action(action="google_ads.customer_get", …)` confirm it and
return `currency_code` + `time_zone` (currency drives the micros math below).

> **NEVER use an MCC / manager account as `customer_id`.** A manager account
> does not serve ads, so Google rejects `google_ads.campaign_create` against it. The
> campaign must go in a **child account**: `customer_id` = the child, header
> `login-customer-id` = the MCC. If the connected account is an MCC, list its
> children with `list_accounts(connector="google-ads")` and
> pick one with `manager = false`.
> See `references/mcc-vs-child-account.md`.

**1. Budget first.** `google_ads.budget_create` returns a resource name like
`customers/<cid>/campaignBudgets/<id>`. Money is in **micros** (see
`references/budget-and-micros.md`). Give each campaign its **own** budget — several
channels reject a shared one.

**2. Campaign.** `google_ads.campaign_create` with `advertising_channel_type`,
`campaign_budget` (the resource name from step 1), a bidding strategy and
`status` (defaults to PAUSED — safe). See `references/schema-campaign-create.md`.

**3. Ad group.** `google_ads.adgroup_create` with `campaign`, `name` and `type` — EXCEPT
Demand Gen, which takes no type. App campaigns auto-create their ad group; don't.
See `references/schema-adgroup-create.md`.

**4. Targeting.** Two layers, and skipping the first one is the classic mistake:

* **Where and in what language — every campaign, every channel.** A campaign with no
  location criteria targets **the whole world**. Always
  `google_ads.campaign_criterion_create_locations` (resolve names first with
  `google_ads.geo_target_search`) and
  `google_ads.campaign_criterion_create_languages`. See `references/campaign-targeting.md`.
  **Demand Gen is the exception:** Google sets its location and language per ad group
  and rejects the campaign criteria — use `google_ads.adgroup_criterion_create_locations`
  and `google_ads.adgroup_criterion_create_languages` on each ad group.
* **Who — per channel.** Search → `google_ads.keyword_create`;
  Shopping → `google_ads.listing_group_create`;
  Display/Demand Gen → `google_ads.adgroup_criterion_create_audiences` (a Demand Gen
  ad group with no audience criteria will not serve).

Verify with `google_ads.campaign_criterion_list` / `google_ads.adgroup_criterion_list`
before activating — a campaign that looks complete but targets the world is worse than
one that is obviously unfinished.

**5. Creative.** Upload assets (`google_ads.image_upload`, `google_ads.asset_create_text`,
`google_ads.asset_create_youtube_video`) then create the ad of the right type. See the
per-channel recipes and `references/creative-assets.md`.

**6. Activate.** Everything is created PAUSED. Launching spends money: show the total budget
and wait for a yes of its own. Then `google_ads.campaign_update`
(and ad group / ad) with `status: ENABLED` — in reverse order (ad → ad group →
campaign). Leave PAUSED while you verify with `google_ads.*_list` reads.
