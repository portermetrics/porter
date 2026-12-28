# Money urns and ids

### Money = decimal-string objects (NOT micros, NOT minor units)

LinkedIn money fields are objects with a **decimal string** amount and a currency
code. Porter takes them as flat `*_amount` + `*_currency` params and nests them:

| Flat params | Becomes |
|---|---|
| `daily_budget_amount:"50.00"`, `daily_budget_currency:"USD"` | `dailyBudget:{amount:"50.00", currencyCode:"USD"}` |
| `total_budget_amount:"1500.00"`, `total_budget_currency:"USD"` | `totalBudget:{...}` |
| `unit_cost_amount:"5.00"`, `unit_cost_currency:"USD"` | `unitCost:{...}` |

The amount is the **human number** ("50.00" = fifty dollars). There is NO ×1,000,000
micros (that's Google) and NO minor-unit/×1 special-casing for zero-decimal
currencies (that's Meta). `currencyCode` MUST equal the ad account's currency —
read it from `list_accounts` / the account before you set budgets.

### URN conventions (digits-only id → URN)
* Ad account → `urn:li:sponsoredAccount:<id>` (body `account`); the bare `<id>` is resolved from the signed `account_id` ref.
* Campaign group → `urn:li:sponsoredCampaignGroup:<id>` (body `campaignGroup`).
* Campaign → `urn:li:sponsoredCampaign:<id>`.
* Creative → `urn:li:sponsoredCreative:<id>`.
* Ad content → `urn:li:share:<id>` or `urn:li:ugcPost:<id>` (creative `content`).

Always pass URNs unescaped, in bodies AND in the `List(...)` query filters of
`linkedin_ads.analytics_get` / `linkedin_ads.creative_list` — e.g.
`accounts: "List(urn:li:sponsoredAccount:<id>)"`. Porter applies LinkedIn's Rest.li
encoding (the URN colons go out as `%3A`); do not pre-escape them yourself.

### Created ids come back as `id` in the response body
On a successful create LinkedIn returns `201` with an empty body and the new id in
its `x-restli-id` header. **Porter relays that header into the response body as
`id`** — so read `result.id` (e.g. `body["id"]`) to get the group/campaign/creative
id and build the URN for the next step in the flow. (You do not need to read raw
headers.)

### Schedules are epoch milliseconds
`schedule_start` / `schedule_end` are **Unix time in milliseconds** integers
(e.g. `1700000000000`) — NOT money objects and NOT seconds. They nest into
`runSchedule:{start,end}`.
