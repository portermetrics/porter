# Geography

## Contribution to change, not share of total

The question is "what moved this number", so rank by **how much of the change**
each slice contributed — not by how big the slice is.

```
contribution_i = (value_i,current − value_i,previous)
share_of_change_i = contribution_i / Σ|contribution|
```

A segment holding 40% of spend that did not move explains **none** of the
movement. A segment holding 4% that doubled may explain most of it. Ranking by
share of total is the single most common way this analysis goes wrong.

Report the entrants and exits too: a segment that appeared or disappeared between
the periods shows up as a large contribution with no baseline, and needs saying
plainly rather than being rendered as an infinite percentage change.

## Two different geographies

Google reports location two ways and they answer different questions:

- **Where the user actually was** — the honest read for "am I paying for clicks
  outside my market".
- **The location the user showed interest in** — which includes people searching
  about a place from somewhere else.

When a campaign is set to "Presence or interest" the gap between the two IS the
finding. Quantify the spend that went to users outside the target market and hand
it to `campaign-settings` in the google-ads-audit skill, which owns the setting change.

## Pick the grain deliberately

Country → region → metro → city. Go one level finer than the question, not four.
A city-level table for a national advertiser is 900 rows in which nothing clears
the volume floor.

## Expansion and exclusion

- **Expansion candidate** — efficient, and constrained (low impression share or
  small spend). Real demand not being served.
- **Exclusion candidate** — real spend, no conversions, over a window long enough
  to mean it.

Be slower with exclusions than with bid adjustments. Excluding a location is
permanent until someone remembers to undo it, and a location with no conversions
in one month is not proven dead.

## The lever

Location bid adjustments and, for larger gaps, splitting geographies into their
own campaigns so budgets stop competing. Say which lever you mean.
