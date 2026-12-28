# Demand Gen

**What you deliver:** whether Demand Gen is earning against the Search baseline,
and an honest framing of what that comparison can and cannot settle.

## The comparison

Same shape as `references/pmax-diagnostics.md`: baseline on **non-brand Search**,
compare CPA or ROAS, rank by spend.

## The caveat that has to be stated

Demand Gen is a **demand-generation** buy: it reaches people who were not
searching yet. Judging it purely on last-click CPA measures the part of its
effect that happens to land in the same attribution window, and misses the part
it was bought for.

So state the lens: *"on last-click, Demand Gen costs 3.2× the Search CPA"* — not
*"Demand Gen is failing"*. If the account has no way to measure incremental lift,
say that is the limit of what the data settles.

## Impression share does not apply

Demand Gen has no Search auction, so `search_impression_share` and its lost-IS
siblings read ~0. **Do not report them here** — a section showing 0% impression
share on a Demand Gen campaign reads as catastrophic and means nothing. See
`impression-share-primer` in the google-ads-reporting skill.

## What is not exposed

Asset-group level detail for Demand Gen is not available through the reporting
fields. Name that gap rather than leaving the section looking thin for no stated
reason.
