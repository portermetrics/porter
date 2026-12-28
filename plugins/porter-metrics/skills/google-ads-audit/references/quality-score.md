# Quality Score erosion

**What you deliver:** the keywords whose quality is slipping, ranked by spend,
each attributed to the component responsible.

## Use the pillars, not the number

**The numeric Quality Score is unusable at keyword-text grain in this
connector** — it sums across ad groups and returns values above 10. Reporting it
produces nonsense like "Quality Score 23".

The three **categorical** pillars work correctly and are what you grade on:

| Pillar | Field | What it says |
|---|---|---|
| Expected CTR | `search_predicted_ctr` | Will people click this ad for this query? |
| Ad Relevance | `creative_quality_score` | Does the ad match the query's intent? |
| Landing Page Experience | `post_click_quality_score` | Is the page useful and fast for this query? |

Each reads BELOW_AVERAGE / AVERAGE / ABOVE_AVERAGE.

## The trend

Pull the pillars per keyword across successive periods and look for pillars
moving **downward** — ABOVE_AVERAGE → AVERAGE → BELOW_AVERAGE. That erosion
raises CPC and lowers position with no alert anywhere.

A keyword that has always been BELOW_AVERAGE is a different (and usually
lower-priority) finding than one that just slipped.

## Attribute the drop

Name the pillar that moved, because each points at a different owner:

- **Expected CTR** falling → the ad is losing its pull. See
  `references/rsa-copy-audit.md`.
- **Ad Relevance** falling → the keyword and the ad have drifted apart, often
  because the ad group accumulated loosely related keywords.
- **Landing Page Experience** falling → the page, its speed, or its match to the
  query. See the "landing page cro" guide (`get_knowledge`).

## Rank by money

Order by the keyword's spend. Quality erosion on a keyword that costs $8 a month
is real and irrelevant.
