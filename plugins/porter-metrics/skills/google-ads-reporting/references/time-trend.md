# Trend attribution

**What you deliver:** the bucket where the metric turned, and what the identity
says drove it.

## The pull

`query_data` with `google_ads_segments_date` plus the base counts — impressions,
clicks, cost, conversions, conversion value. **Pull counts, not rates**: derive
every rate yourself, because the native ratio fields are unreliable at the
account aggregate. See `references/metric-relationships.md`.

Choose the bucket from the window: daily below ~6 weeks, weekly for a quarter,
monthly beyond. A daily series across a year is noise with a shape.

## Finding the inflection

Look for where the level shifts, not where the line is lowest. A metric that has
been declining steadily for six months has no inflection point this month, and
reporting the worst week as "when it started" sends the reader hunting for a
cause that does not exist.

Distinguish three shapes and say which one you found:

- **Step change** — a sharp move that persists. Usually something changed:
  budget, target, tracking, a campaign paused. Check
  `change-history` in the google-ads-audit skill.
- **Drift** — a slow slope with no single break. Usually competitive or seasonal.
- **Spike** — a move that reverted. Often not worth acting on at all.

## Naming the driver

Once you have the bucket, decompose it through the funnel identity: the metric
moved because *this* factor moved while *that* one held. That clause is the
finding; the chart is its evidence.

Correlating with account edits is legitimate and must stay a correlation —
sequence is not cause.
