# Schema campaign create

### Schema — `microsoft_ads.campaign_create`

Discover the live params_schema with
`list_actions(task="create a Microsoft Ads campaign", connector="microsoft-ads")`.

**Required body params**
- `CustomerAccountId` (header, string, numeric) — must equal the account's numeric id.
- `name` (string) — campaign name.
- `campaign_type` (enum) — `Search`, `Shopping`, `Audience`, `DynamicSearchAds`,
  `PerformanceMax`, `Hotel`. Fixed at create; use `Search` for a standard
  keyword + RSA campaign.
- `budget_type` (enum) — `DailyBudgetStandard` (spend evenly) or
  `DailyBudgetAccelerated` (spend as fast as possible).
- `daily_budget` (number) — decimal in the account currency, e.g. `50.00`. NO
  micros (see `references/budget-units.md`).

**Required headers** — `CustomerId`, `CustomerAccountId` (see
`references/connector-slug-and-headers.md`).

**Optional**
- `status` — `Active` | `Paused`. Defaults to **`Paused`** (safe).
- `time_zone` — e.g. `PacificTimeUSCanadaTijuana` (the connector default).
- `bid_strategy_type` — see `references/campaign-types-and-bidding.md`.
- `languages` (array) — e.g. `["English"]`.

Response: `CampaignIds` (array) — read `[0]` for the new campaign id.
`campaign_type`, `time_zone` and `languages` are set at create and not editable via
`microsoft_ads.campaign_update`.
