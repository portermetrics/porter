# Wasted spend — the roll-up

**What you deliver:** one dollar figure and a percentage of spend, then the top
leaks by scope, each with its dollars and a recommended action.

## The scopes

Waste is counted at four grains, from broadest to finest: campaign → ad group →
keyword → search term. **Count each dollar once.** A wasted search term sits
inside a wasted ad group; adding both double-counts and produces a headline
number larger than the account's spend, which destroys the whole report's
credibility.

Attribute each dollar to the **finest** scope that explains it, and roll upward.

## The bar

Waste is spend that returned ~0 conversions, or cost materially more per
conversion than target, over a window long enough to judge. Two guards:

- **Volume gate.** A keyword with 3 clicks and no conversion is not waste, it is
  noise. Set a minimum spend or click threshold and state it.
- **Brand.** Judge against the non-brand baseline, per
  `references/brand-vs-nonbrand.md`. Brand's flattering CPA otherwise makes
  everything else look wasteful.

## Getting there

The search-term layer — usually the largest and most actionable slice — comes
from `google_ads_analysis.search_term_insights`, which already splits measured
from estimated dollars. Campaign and ad-group waste come from a `query_data`
pull at those grains.

## Saying it honestly

Recovered spend is **spend that stops being wasted, not profit**. Blocking a term
does not return its budget; the money reallocates and often finds another query.
And never add a measured figure to a modelled one — see
`search-terms-contract` in the google-ads-search-terms skill.
