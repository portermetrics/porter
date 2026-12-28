# Unserved demand

**What you deliver:** the queries worth building for, grouped into what to add —
keywords, ad groups, content, or an answer the landing page is missing.

## Where it comes from

The same pull the rest of the cluster uses. Two signals carry it:

- **`winning[]` from `google_ads_analysis.search_term_ngrams`** — themes that
  convert, aggregated across many low-volume terms so they are visible at all.
- **The `unresolved` intents and un-owned terms from
  `google_ads_analysis.search_term_classifier`** — queries that converted with no
  keyword of their own catching them.

## The four kinds of opportunity

| Signal | What to build |
|---|---|
| A converting term with no matching keyword | Add the **keyword**, at the match type the term justifies |
| A converting theme spread over many terms | A new **ad group** with its own ads, so the copy can answer it |
| Questions and comparisons with volume, weak conversion | **Content** — the query wants an answer, not a product page |
| A recurring objection or qualifier in the terms | An **answer on the landing page** the ads already send traffic to |

The last two are the ones normally missed, and often the cheapest: the traffic is
already being paid for and the page simply does not address what was asked.

## Sanity checks before recommending

- **Is it already covered?** A term catching against an existing keyword through
  broad match may not need its own. Check the labels first —
  `references/search-term-labels.md` names the owning keyword.
- **Is it just the brand?** Head brand terms are not an expansion opportunity;
  the account already owns that demand.
- **Is there enough of it?** One conversion is not a theme. Say the volume behind
  each idea so the reader can judge.

## Framing

These are **hypotheses with evidence**, not forecasts. Say "this theme has 340
clicks and 9 conversions with no keyword of its own" — never "adding this will
bring 9 more conversions a month".
