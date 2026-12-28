# Naming the driver

## The identity

```
Impressions ──(×CTR)──▶ Clicks ──(×CVR)──▶ Conversions ──(×AOV)──▶ Conversion value
Cost = Clicks × CPC          (= Impressions × CPM ÷ 1000)

CTR  = clicks / impressions     CPC  = cost / clicks       CPM  = cost / impressions
CVR  = conversions / clicks     CPA  = cost / conversions
ROAS = value / cost             AOV  = value / conversions
```

Read it as a cascade. Every metric is the product or ratio of its neighbours, so
**every movement has a nameable driver**.

## The rule

- When a metric moves, **name its dominant driver from the identity**. A rate →
  its numerator and denominator ("CTR fell because clicks dropped while
  impressions rose"). A volume → its volume × rate factors ("conversions =
  clicks × CVR"). One concise clause, with figures — not a full equation.
- **It stays objective.** This is the identity's arithmetic, never a causal
  guess. A cause that lives OUTSIDE the identity — seasonality, mix shift,
  auction pressure — is flagged as an **interpretation**, never stated as the
  observed driver.
- **The driver is a lever, not a template.** It tells you where to act ("CTR fell
  on rising impressions → targeting or relevance"); the recommendation itself
  still takes judgment, because a driver can have an off-identity cause.

## Where it lands

The driver is the diagnosis you report, and the reason behind each recommendation.

## Getting the numbers

`google_ads_analysis.funnel_metrics` computes the whole cascade with its
period-over-period deltas in one call, and derives every rate from base counts on
purpose — Google's native ratio fields are unreliable at the account aggregate
(a verified pull returned a 0.0 conversion rate alongside 100 conversions).

`google_ads_analysis.verify_snapshot` recomputes the same derived metrics from
any set of rows you already have, and raises the flags a write-up must respect.
Run one of the two before publishing a number; do not divide by hand.
