# Budget units

### Budgets and bids — plain decimals, NO micros

Microsoft Advertising takes money as a **decimal in the account currency**, the
amount a human says:
- `daily_budget: 50.00` means $50/day (in USD accounts), `25.50` means $25.50/day.
- `cpc_bid: 1.50`, `bid_amount: 2.00` are dollars-and-cents bids.

Do NOT multiply by 1,000,000 (that is **Google Ads** micros) and do NOT multiply by
100. A `daily_budget` of `50` is fifty units of currency, full stop. `budget_type`
(`DailyBudgetStandard` / `DailyBudgetAccelerated`) controls the pacing, not the
amount.

There is no per-currency offset to worry about: the value is sent through verbatim
as Microsoft's `DailyBudget` / `CpcBid.Amount` / `Bid.Amount`.
