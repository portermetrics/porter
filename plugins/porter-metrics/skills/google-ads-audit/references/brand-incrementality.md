# Brand incrementality

**What you deliver:** the account's numbers with brand removed, the size of the
leak, and an honest statement of what the split can and cannot prove.

## The call

```
execute_action("google_ads_analysis.brand_incrementality", {
  "brand_terms": ["<brand>", "<product>"],
  "competitor_terms": ["<rival>"],
  "date_range": {"preset": "last_month"}
}, account_id="<id>")
```

It pulls the campaigns, the previous equal-length period and the search terms
itself, and detects the account's mode.

## The two modes

- **Mode A — no dedicated brand campaign.** Brand demand is being caught by
  generic campaigns. The split has to be made at search-term grain, and the
  finding is usually "your generic campaigns look efficient because they are
  quietly harvesting your own name".
- **Mode B — a brand campaign exists.** Then the question is leakage: how much
  brand traffic the non-brand campaigns are *also* catching, which both inflates
  their numbers and competes with the brand campaign.

The matcher is misspelling-aware, so a brand caught as a near-miss still counts
as brand.

## What to say

Report brand, non-brand and blended side by side — never the blended figure
alone. The pattern to expect: a brand line that is a small share of spend
carrying a large share of value, propping up a blended ROAS that flatters the
real demand-gen work.

Then state the caveat plainly: **branded conversions were largely going to happen
anyway.** This analysis sizes them, it does not prove them incremental. The only
honest way to measure brand's true contribution is a brand-holdout or
geo-incrementality test — name that as the next step when brand is a large share
of results.

The full rule and where it plugs into every other analysis is
`references/brand-vs-nonbrand.md`.
