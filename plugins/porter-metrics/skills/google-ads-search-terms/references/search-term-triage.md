# Search-term triage — per term, in money

**What you deliver:** every search term labelled Winning / Watch / Waste, with
the dollars at risk and its destination.

## The call

```
execute_action("google_ads_analysis.search_term_performance", {
  "brand_terms": ["<brand>"],
  "target_cpa": 45,                       // or "roas_breakeven": 2.5 for ecommerce
  "date_range": {"preset": "last_month"}
}, account_id="<id>")
```

The action detects the business model from whether conversion value is present:
with value it judges on ROAS, without it on CPA and zero-conversion spend. Do not
override that by hand.

## Reading the output

- `terms[]` — each with its bucket, `dollars_at_risk` and `destination`.
- `rollup` — the account benchmark the buckets were judged against.

The benchmark is the account's own, not an industry number. Say so when you quote
it: "waste" here means "worse than this account's own average", which is the only
bar that survives scrutiny.

## What this does not decide

Whether a term is *relevant* to the keyword that caught it, and whether two
keywords are fighting over it, are separate questions — read
`references/search-term-labels.md`. And a per-term verdict never justifies a
list-level negative on its own: check the blast radius first.
