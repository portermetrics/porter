# Which campaign moved it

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

## Concentration

Alongside the movement, report how concentrated the account is: the share of
spend and of return held by the top 1, 3 and 5 campaigns.

A single campaign holding 70% of spend is a structural risk worth stating even
when nothing moved — every account-level number is really that campaign's number,
and the averages hide everything else.

## Cross-cut by campaign type

Split the contribution by `google_ads_campaign_advertising_channel_type`. "Search
grew and PMax shrank" is a different story from "the account grew", and the two
are invisible in a single blended figure.

## The boundary

This locates the campaign. Whether to fund it, cut it or fix it first belongs to
`spend-allocation` in the google-ads-audit skill, which judges efficiency against the non-brand
baseline and the budget cap. Keep them separate: "PMax drove the drop" and "cut
PMax" are different claims and the second needs more evidence.
