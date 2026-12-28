# Budget pacing

**What you deliver:** a projected end-of-period spend per campaign, a pacing
verdict, and — where it matters — the reason the money is not moving.

## The numbers

Daily budgets come from `google_ads.budget_list` (a connector action);
daily spend from a `query_data` pull with `google_ads_date`.

```
expected_period_spend  = daily_budget × days_in_period
run_rate               = spend_to_date / days_elapsed
projected_period_spend = run_rate × days_in_period
pace                   = projected_period_spend / expected_period_spend   // 1.00 = on plan
utilization_to_date    = spend_to_date / (daily_budget × days_elapsed)
```

Google's budgets are daily and it may overspend up to 2× on a given day, truing
up across the month. Treat the daily budget as *monthly ÷ days*, not a hard
ceiling.

## Verdicts

| `pace` | Base verdict | Then qualify |
|---|---|---|
| > 1.15 | **over-pacing** | `budget_lost_IS > 0` → **capped** (a real budget cap). Otherwise burning fast but not yet losing reach — watch it. |
| 0.85–1.15 | **on-track** | — |
| < 0.85 | **under-pacing** | `budget_lost_IS ≈ 0` **and** `rank_lost_IS > 0` → **rank/demand-limited**. Otherwise genuinely under-delivering: bids too low, budget too high, or paused mid-period. |

## The two findings that matter

- **Over-pacing and capped** is the loudest: proven demand it cannot buy. Either
  throttle to hold the monthly number, or fund it — defer the efficiency call to
  `references/spend-allocation.md`.
- **Under-pacing and rank-limited** is a trap. It looks like idle budget, but more
  budget does nothing. **Do not recommend raising it**; the fix is bids and
  quality. See `impression-share-primer` in the google-ads-reporting skill.
- Under-pacing and genuinely idle is still worth surfacing: money reserved and
  not working.
