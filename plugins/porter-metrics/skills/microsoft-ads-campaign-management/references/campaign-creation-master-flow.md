# Campaign creation master flow

### Master flow — Microsoft Ads search campaign end-to-end

Every write runs through `execute_action(action="microsoft_ads.<verb>", account_id=<ref>, params={...})`.
Discover the exact action + its params_schema with
`list_actions(task="create a Microsoft Ads campaign", connector="microsoft-ads")`.
Every create defaults to `status: "Paused"` for safety — activate at the end.

```
discover account → microsoft_ads.campaign_create → microsoft_ads.adgroup_create
   → microsoft_ads.keyword_create (one per term) → microsoft_ads.ad_create (Responsive Search Ad)
   → (verify with *.list) → set status Active
```

**0. Discover identifiers**
- The ad account: `list_accounts(connector="microsoft-ads")` → a signed `account_id`
  ref plus the numeric account id like `1234567890`. That numeric id is ALSO the
  `CustomerAccountId` header on every campaign/adgroup/ad/keyword call.
- `CustomerId`: the manager/customer that owns the account. If you don't have it,
  `microsoft_ads.account_list` (Search Accounts) returns accounts the user can access.
- You do NOT pass source_user_id or company_id — `execute_action` resolves identity
  from the signed `account_id` ref. Just pass `account_id=<ref from list_accounts>`
  plus the business params.

**1. Create the campaign** — `action="microsoft_ads.campaign_create"`

```json
{
  "action": "microsoft_ads.campaign_create",
  "account_id": "<ref from list_accounts>",
  "params": {
    "CustomerAccountId": "1234567890",
    "CustomerId": "<manager id>",
    "name": "<campaign name>",
    "campaign_type": "Search",
    "budget_type": "DailyBudgetStandard",
    "daily_budget": 50.00,
    "status": "Paused"
  }
}
```

`CustomerAccountId` MUST equal the account's numeric id. `campaign_type` is fixed at
create. `daily_budget` is a plain decimal in the account currency — NO micros (see
`references/budget-units.md`). Response returns `CampaignIds` (an array; read `[0]`).

**2. Create the ad group** — `action="microsoft_ads.adgroup_create"`

Required: `campaign_id` (+ the CustomerId/CustomerAccountId headers), `name`.
Optional `cpc_bid` (decimal), `start_date`/`end_date` (`M/D/YYYY`), `language`,
`network`. Response: `AdGroupIds[0]`. See `references/schema-adgroup-create.md`.

**3. Add keywords** — `action="microsoft_ads.keyword_create"` (one call per keyword)

Required: `ad_group_id`, `text`, `match_type` (`Broad` | `Phrase` | `Exact`).
Do NOT put match-type punctuation in `text` — use `match_type`. Optional
`bid_amount` (decimal). See `references/schema-keyword-create.md`.

**4. Create the Responsive Search Ad** — `action="microsoft_ads.ad_create"`

Required: `ad_group_id`, `headlines` (3–15 strings), `descriptions` (2–4 strings),
`final_urls` (array, usually one). Optional `path1`/`path2`. Porter wraps each
headline/description into Microsoft's `AssetLink`/`TextAsset` shape for you.
See `references/schema-ad-create.md`.

**5. Verify + activate** — `microsoft_ads.campaign_list` / `microsoft_ads.adgroup_list` /
`microsoft_ads.ad_list` / `microsoft_ads.keyword_list` to confirm. Activating spends
money: show the total budget and wait for a yes of its own, then
`microsoft_ads.campaign_update`/`microsoft_ads.adgroup_update`/`microsoft_ads.ad_update` with
`status: "Active"`. To remove, use `microsoft_ads.campaign_delete` / `microsoft_ads.adgroup_delete` /
`microsoft_ads.ad_delete` / `microsoft_ads.keyword_delete` (real DELETE; deleting an ad group
removes its child ads and keywords).
