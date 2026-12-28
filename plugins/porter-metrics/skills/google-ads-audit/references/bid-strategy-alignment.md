# Target vs actual

**What you deliver:** per campaign on a target strategy — the target, the actual,
the gap, and whether the target is throttling the campaign.

## Read the target from the connector, NOT from query_data

**This is the trap.** The per-campaign target and budget fields in `query_data`
are **fan-out corrupted**: the same field returns different values depending on
the shape of the query. A tROAS reading 36 (3,600%) against a real ROAS of 1.2×
is that artifact, not the account.

Pull the true target with `execute_action("google_ads.campaign_list", …)`. From
`query_data`, trust only `google_ads_campaign_bidding_strategy_type`.

## Units

- **tCPA is in micros** — divide by 1e6 before comparing to a dollar CPA.
- **tROAS is a ratio** — `4.0` means 400%.

If the connector value is *also* far off, weigh a portfolio-shared target, an
internal value scale, or a genuine misconfiguration. Surface both numbers; do
not assume which is right.

## The bands

**Target CPA** — actual CPA = cost ÷ conversions.

| Gap | Verdict |
|---|---|
| actual ≥ ~1.2× target | 🔴 **too tight** — Google cannot hit it, so it throttles spend |
| actual ≤ ~0.8× target | 🟡 **too loose** — room to tighten |
| between | ✅ aligned |

**Target ROAS** — actual = `google_ads_conversion_value_per_cost`. The direction
inverts: actual ≤ ~0.8× target is **too tight**; actual ≥ ~1.2× target is **too
loose**.

Rank by spend: the most-off targets on the biggest spenders first.

## When not to recommend

No conversions, or thin volume, means the "actual" is noise. Flag it and say the
target cannot be judged yet. Recommending a target change off three conversions
is how a campaign gets destabilised.
