# The existing negative map

**Negatives are not keywords.** Counting or listing keywords from a raw read (a
`google_ads.*_list` action, GAQL on `ad_group_criterion`), rows with
`ad_group_criterion.negative = true` — and campaign-level or shared-list
negatives — are exclusions, not active keywords. Split them before any count:
active = `type = 'KEYWORD' AND negative = FALSE`. Report them apart ("45
keywords + 30 negatives", never "75 keywords").

**What you deliver:** the account's full negative inventory, and a redundancy
verdict on every candidate you were about to recommend.

## The call

```
execute_action("google_ads_analysis.negative_keywords", {
  "candidates": [{"text": "free", "match": "phrase"}, {"text": "jobs", "match": "phrase"}]
}, account_id="<id>")
```

`candidates` is optional — omit it to just read the map.

## Why this is not a `query_data` question

Negatives are **configuration, not metrics**. They have no reporting fields at
all, so a `query_data` pull returns nothing and looks like an account with no
negatives. This action reads them through the connector's GAQL path. Do not try
to substitute a reporting query.

## What comes back

`inventory` — negatives by campaign, by ad group, and by shared list, with the
campaigns each list is attached to. `candidates_summary` — for each candidate,
whether an existing negative already covers it, and which one.

Coverage is computed with Google's real negative-match semantics, which do not
behave like the positive ones: EXACT blocks only the identical query (negatives
have no close variants), PHRASE blocks any query containing the phrase
contiguously, BROAD blocks any query containing all its words in any order. That
is why a negative can block far more than the person adding it expects.

**What it does NOT check:** whether a candidate would block one of the account's
own active keywords. Nothing here reads the positive keyword list, so that
judgment is still yours — and it is the one that turns a good negative into an
expensive one.

## Never applied automatically

This reads. Adding a negative changes what the account serves and is the
advertiser's decision — present the list, let them approve it.
