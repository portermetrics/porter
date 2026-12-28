# Match types

**What you deliver:** the spend share and efficiency per match type, and whether
the account is over-concentrated or missing a type entirely.

## The pull

`query_data` with `google_ads_keyword_info_match_type` plus cost, clicks,
conversions and value. Aggregate to the three types, and report share of spend
alongside CPA or ROAS for each.

## Reading concentration

- **Everything on exact** — tight control, but the account only ever reaches
  demand it already thought of. Look for the missing themes in
  `references/search-term-ngrams.md`'s winning list.
- **Everything on broad** — maximum reach, and the search terms report is where
  you find out what it cost.
- **No phrase at all** — often just an untested middle ground rather than a
  decision.

## The verdict depends on the signal, not the type

Broad match hands targeting to Google's model. That is a good trade **when the
account gives the model something real to optimise toward** — down-funnel
conversions with values, enough volume, a working feed of offline results — and a
bad one when it is optimising toward a page view.

So never judge broad match on its own. Check `conversion-tracking` in the google-ads-audit skill
first: broad match on a weak conversion signal is the most reliable way to spend
a budget on nothing, and the fix is the tracking, not the match type.

## What follows

Concentration is context, not an action. The action comes from the search terms
the types actually caught — see `references/search-terms-audit.md`.
