# Search-term labelling

**What you deliver:** every term labelled on four axes, plus the edge cases that
need your judgment named explicitly.

## The call

```
execute_action("google_ads_analysis.search_term_classifier", {
  "brand_terms": ["<brand>"], "competitor_terms": ["<rival>"], "geo_terms": ["<region>"],
  "date_range": {"preset": "last_month"}
}, account_id="<id>")
```

For cannibalisation on its own — which keyword should own a contested term, and
the negatives that would route it there — call
`google_ads_analysis.search_term_duplicates` instead. Both derive the account's
naming convention themselves; you do not need to call another tool before it.

## The axes

- **brand class** — brand / competitor / generic, misspelling-aware. `brand_leak`
  means a brand term is being caught by non-brand campaigns: real money spent to
  buy traffic the account would have had anyway.
- **intent** — what the searcher wanted. `unresolved` means decide it yourself.
- **cannibalisation** — the owning keyword, the competitors, and the negatives
  that would route the term. Segment and test campaigns are quarantined on
  purpose: the same keyword replicated deliberately is not cannibalisation.
- **relevance** — the (term × keyword) pairs. The engine emits the pairs; the
  verdict is yours. "Did this keyword deserve to trigger this query" is a
  business judgment, not arithmetic.

## The edge cases

`needs_confirm` with its `confirm_reasons` marks every term the engine will not
call on its own — an ambiguous competitor name that is also a common word, a
possible misspelling, a cross-geo overlap that may be intentional. Decide each
one and say why. Leaving them undecided and reporting the count is not an answer.
