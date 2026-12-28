# N-gram mining — waste and themes

**What you deliver:** two ranked lists — negatives to add at list level, and
themes to expand into keywords or ad groups.

## The call

```
execute_action("google_ads_analysis.search_term_ngrams", {
  "brand_terms": ["<brand>", "<product>"],
  "competitor_terms": ["<rival>"],
  "target_cpa": 45,                       // lead-gen; use roas_breakeven for ecommerce
  "date_range": {"preset": "last_month"}
}, account_id="<id>")
```

Use that ref exactly. Do not pull search terms with `query_data` and aggregate
them yourself: the n-gram construction, the stop-word handling, the
ecommerce-vs-lead-gen detection and the blast-radius guards are all decisions
that must not be re-made per run.

The action pulls the COMPLETE report itself. That is deliberate — the long tail
IS the signal, and a top-N slice undercounts every figure it reports.

## What comes back

`waste[]` — negative candidates, ranked by cost. `winning[]` — converting themes.
`rollup` — the totals, including `waste_cost` and `needs_confirm_count`.

Brand n-grams are excluded from waste by construction: brand traffic is defence,
never waste.

## The flags are not verdicts — adjudicate them

Every waste candidate the engines return carries `needs_confirm` when it is one
of the four dangerous calls. Do not recommend a negative for a flagged one
until you have decided it:

| flag | what it means | how to decide |
|---|---|---|
| `broad_blast_radius` | the token is load-bearing — most terms contain it | negativing it would gut the account. Almost always **review**, never auto-negative |
| `rides_brand_traffic` | it also appears inside converting brand terms | check whether the brand traffic would be blocked too |
| `competitor_conquest` | a rival's name, 0 conversions | a conquest decision the advertiser makes, not junk |
| `has_some_conversions` | low ROAS, but not zero | cutting it removes real revenue |

A flagged candidate downgrades to `review`. Say why in one line — that line is
what the advertiser reads before approving.

## Before recommending anything

Run `google_ads_analysis.negative_keywords` and check your candidates against the
map that already exists — see `references/negative-keywords.md`. Recommending a
negative that is already in place costs the advertiser's trust more than the
negative saves.

Also sanity-check the winning list: n-grams that are simply the brand head terms
the account already owns are not a theme to "expand".
