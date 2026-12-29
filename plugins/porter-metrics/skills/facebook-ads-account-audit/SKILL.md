---
name: facebook-ads-account-audit
description: Audit a Facebook ad account - wasted spend, tired creatives with high frequency and falling CTR, budget spread too thin, weak audiences and placements, and pixel health - and return prioritized actions. Use when the user asks for a Facebook ads audit, a diagnosis, why results dropped, creative fatigue, or what to improve.
---

# Audit a Facebook ad account

Work from data, at most six reads, then conclude. Independent reads can run together.

1. **Trend**: `spend, impressions, clicks, frequency` and the account's result metric for the period, with `compare_date_range` for the previous one.
2. **Campaigns**: spend, results and cost per result by `campaign_name`.
3. **Ads**: spend, frequency, CTR and results by `ad_name`, for the campaigns that hold most of the spend.
4. **Audience and placement**: one query by age and gender, another by `publisher_platform` and `platform_position`.
5. **Structure and tracking**, when results depend on the site: `facebook_ads.adset_list` and `facebook_ads.pixel_health_get`.

## Reading it

| Signal | Likely meaning | Action |
|---|---|---|
| Frequency rising and CTR falling for the same ad | Creative fatigue | New creative, same audience |
| Frequency stable and CTR falling | Message or offer lost interest | Test another angle |
| CTR stable and cost per result rising | Landing page, tracking or auction | Check the page and the pixel first |
| Many ad sets with few results each | Budget too thin to learn | Merge similar audiences |
| Spend without results, enough volume | Waste | Pause, after the user agrees |

Judge an ad only with enough data: at least 1,000 impressions for CTR, and spend of two or three times the target cost per result for conversions. Below that, say the sample is small. Correlation is not cause: separate what the data shows from what you infer.

## Deliver

Three to five findings ordered by money at stake. For each: the figure, what it means, the action. Close with what could not be verified. Change nothing during an audit.

## Checklist

- **Before:** Inventory campaign objectives, statuses, budgets, optimization events, delivery warnings and active ad sets. Pull the last 28 complete days unless another range is requested. Compare the configured event with the business goal.
- **During:** Check active campaigns with no delivering ads, mismatched events, budget concentration, duplicate targeting where observable and missing tracking. Separate confirmed errors from possible causes. Route specific delivery errors to troubleshooting.
- **Answer:** Rank findings by affected spend. For each show object ID, evidence, risk, suggested fix and how to verify it. State which checks could not run.
