# Budget and micros

### Changing the budget of a campaign that already exists

Use **`google_ads.budget_update`** — it edits the budget resource in place:

```
execute_action(action="google_ads.budget_update", account_id=…, params={
    "customer_id": "1234567890",
    "resource_name": "customers/1234567890/campaignBudgets/456",
    "amount_micros": "25000000"          # $25.00/day
})
```

Do **not** try to do it through `google_ads.campaign_update`. Passing a new
`campaign_budget` there fails with
`IMMUTABLE_FIELD: The field attempted to be mutated is immutable. (campaign.campaign_budget)`
on Performance Max and other campaign types — a campaign keeps the budget it was
created with, so the budget itself is what you mutate. Creating a second budget with
`budget_create` does not help either: there is no way to reassign it.

Get `resource_name` from `google_ads.budget_list`, or from `google_ads.campaign_list`
selecting `campaign.campaign_budget`. Only the fields you send change
(`amount_micros`, `name`, `delivery_method`).

### Money in Google Ads = micros

Every monetary field — `amount_micros`, `cpc_bid_micros`, `target_cpa_micros`,
`cpc_bid_ceiling_micros` — is in **micros**: `1 currency unit = 1,000,000 micros`.
This is true for ALL currencies, including zero-decimal ones like COP or JPY
(Google does NOT skip the ×1,000,000 for them — unlike Meta, where zero-decimal
currencies use ×1).

| You want | micros value |
|---|---|
| 20,000 COP/day budget | `20000000000` |
| $1.00 USD CPC bid | `1000000` |
| $15.00 target CPA | `15000000` |

Always read the account currency first
(`execute_action(action="google_ads.customer_get", …)` → `currency_code`) so the
human-facing number you confirm with the user matches.

### Budget is a separate resource
`google_ads.budget_create` (endpoint `campaignBudgets:mutate`) returns
`customers/<cid>/campaignBudgets/<id>`. Pass THAT as `campaign_budget` on
`google_ads.campaign_create`. Create the budget first.

### Use a non-shared budget per campaign
Set `explicitly_shared: false` and create a fresh budget per campaign. Reusing one
budget across campaigns makes it shared, and **Video / Demand Gen / App /
Performance Max reject shared budgets** (`BIDDING_STRATEGY_TYPE_INCOMPATIBLE_WITH_SHARED_BUDGET`
/ `CAMPAIGN_CANNOT_USE_SHARED_BUDGET`). Search tolerates a shared budget, but
one-budget-per-campaign is the safe default.
