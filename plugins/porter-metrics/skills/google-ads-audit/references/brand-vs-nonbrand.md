# Brand vs non-brand — a step, not a footnote

**Read this before you judge any Google Ads performance number.**

## Why

Branded searches are **demand capture, not demand generation**. The searcher
already knew the brand and typed it; the ad largely intercepts a click that would
have gone to the organic result anyway. So branded conversions are **largely
non-incremental** — they were very likely to happen without the ad.

Because brand clicks are cheap and ultra-high-intent, branded campaigns post
artificially excellent CPA and ROAS. Blended into account totals they **flatter
the whole account** and make the paid demand-gen effort look better than it is.

Brand PPC is not worthless — it defends the SERP against competitors bidding on
the advertiser's name, and controls the message. The rule is: **treat it as
defence; do not count it as demand-gen performance.**

## The rule

1. **Classify.** Brand = the query, keyword or campaign contains a token from the
   account's brand-term list. Apply it at search-term, keyword AND campaign level
   — a dedicated "Brand" campaign counts as brand.
2. **Report the split.** Brand vs non-brand vs blended, for spend, conversions,
   value, CPA and ROAS. Never a single blended number on its own.
3. **Baseline on non-brand.** Every "is this efficient?" judgment compares against
   the non-brand baseline. Brand must never flatter the bar the other campaigns
   are measured against.
4. **Treat brand campaigns as defensive.** Note the role; do NOT hold up their
   40×+ ROAS as a target for anything else to emulate.
5. **State the incrementality caveat.** Say plainly that branded conversions were
   likely to happen anyway. Sizing brand's true contribution honestly needs a
   brand-holdout or geo-incrementality test — out of scope for a data-only audit,
   and the right next step when brand is a large share of results.

## Getting the split

`google_ads_analysis.brand_incrementality` does this for a whole account and
returns the split, the leakage, and the previous-period comparison. The
search-term engines take the same `brand_terms` list — reuse one list across the
whole analysis so the split cannot disagree with itself.

The brand-term list is **per-account input, never hardcoded**. Infer it from the
account (brand campaign names, the company name) and confirm the doubtful ones.

## Honesty caveat

The cleanest split is at search-term grain, which is directional: it excludes
non-search-term spend, and offline-import value can straddle the line. Report it
as "brand carries ~X% of value; the non-brand baseline is ~Y", not as a precise
reallocation, and cross-check against the account total minus brand.
