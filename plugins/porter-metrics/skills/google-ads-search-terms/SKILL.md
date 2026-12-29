---
name: google-ads-search-terms
description: Review Google Ads search terms, find the searches that waste money and prepare negative keywords and new keywords for approval. Use when the user asks about search terms, search queries, negative keywords, match types or irrelevant clicks.
---

# Google Ads search terms

1. Agree on two things: the brand names, and what a good result is (target CPA or ROAS). Infer them from the account and confirm only what is doubtful.
2. Run the analysis with `read_action`, never `execute_action`: none of these changes the account. Each one reads its own data, so there is no need to fetch rows first:
   - `google_ads_analysis.search_term_insights`: the money by type of problem.
   - `google_ads_analysis.search_term_ngrams`: the words that repeat across wasteful searches.
   - `google_ads_analysis.negative_keywords`: the negatives the account already has.
3. Present negatives in a table: term, match type, level, cost in the period and why. Check that none blocks a search that converts or an existing keyword.
4. Add them only after the user approves the list.

Keep measured cost apart from estimated savings: past cost is a fact, savings are not.

## More detail

- `references/search-terms-audit.md`: search terms audit
- `references/search-term-ngrams.md`: search term ngrams
- `references/search-term-triage.md`: search term triage
- `references/search-term-labels.md`: search term labels
- `references/negative-keywords.md`: negative keywords
- `references/search-terms-contract.md`: search terms contract
- `references/match-types.md`: match types
- `references/search-term-opportunity.md`: search term opportunity
