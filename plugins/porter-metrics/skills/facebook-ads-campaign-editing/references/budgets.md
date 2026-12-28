# Budgets

### Amounts — the one safe rule

Pass the budget EXACTLY as the user said it on `daily_budget_amount` /
`lifetime_budget_amount` (campaign, ad set, and their updates). The bid is the same: `bid_value`.
**NEVER multiply by 100.** The connector reads the account's currency and minimum live, converts
to Meta's minor units (USD ×100, COP / JPY / CLP / KRW ×1 …) and validates. There is no reason to
read the currency or the budget yourself with `object_read`.

- "300.000 COP al día" → `300000` · "$30 a day" → `30` · "30,50 USD" → `30.50`.
- Raw `daily_budget` / `lifetime_budget` / `bid_amount` are rejected (400) — they were removed.

**Normalise what the user wrote** (no thousands separators, `.` for decimals):
Latin-American `300.000` = 300000, `1.500.000` = 1500000, `300.000,50` = 300000.50; US
`300,000` = 300000; `300k` / `300 mil` = 300000; `1,5 millones` = 1500000. When unsure how to read
an amount, ASK — never guess on money.

**Currency mismatch.** An account has one currency; budgets are always in it. If the user names
another ("$30" on a COP account), confirm the intent in the plan before creating.

**Large-budget guard.** Above ~5000× the account minimum the connector refuses and asks for
`confirm_large_budget: true`. Re-confirm the exact amount with the user first; send the flag only
if they meant it.

### CBO vs ABO

| Mode | Set | Budget lives on |
|---|---|---|
| ABO (default) | `is_campaign_budget_optimization: false` | every ad set; none on the campaign |
| CBO | `is_campaign_budget_optimization: true` | the campaign only; none on the ad sets |

Brief says "campaign budget", "Advantage campaign budget", "let Meta distribute" → CBO. "Budget
per ad set", "A/B test", "fixed budget per segment", or silent → ABO. A total split across N ad
sets under ABO: divide it and show each share in the plan. A budget on the wrong level is
rejected; `is_adset_budget_optimization` does not exist.

**`is_adset_budget_sharing_enabled`** means ad sets lend each other up to 20 % of budget — not
CBO. Always send `false` (Meta requires the field; Porter fills `false` if you forget); never
`true` together with a campaign budget (4834002).
