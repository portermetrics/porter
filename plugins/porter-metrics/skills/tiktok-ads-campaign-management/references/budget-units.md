# Budget units

### TikTok budgets — whole currency units, no x100

Unlike Meta (which uses minor units / cents), **TikTok takes the literal
account-currency amount**: `"budget": 50` means $50.00. NEVER multiply by 100.
Pass the user's number as-is; the connector does not convert.

Minimums (USD, scale per currency): **campaign daily ≥ ~$50**, **ad group daily ≥ ~$20**.
TikTok rejects below-minimum budgets server-side.

`budget_mode`: `BUDGET_MODE_DAY` (resets daily), `BUDGET_MODE_TOTAL` (lifetime,
needs `schedule_end_time`), `BUDGET_MODE_INFINITE` (no budget at that level —
budget lives elsewhere).

- **ABO (default)**: campaign `budget_mode: BUDGET_MODE_INFINITE`, real `budget` on
  each ad group.
- **CBO**: campaign `budget_optimize_on: true` + campaign `budget` + `budget_mode`;
  leave budget off the ad groups.
