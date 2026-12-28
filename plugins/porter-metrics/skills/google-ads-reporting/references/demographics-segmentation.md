# Demographics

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

## What is exposed, and what is not

`google_ads_age` and `google_ads_gender` are available. **Parental status and
household income are not exposed** through this connector. If the user asks for
them, say so plainly — do not substitute a proxy and do not report an empty
result as "no signal".

## The "undetermined" bucket

A large share of impressions typically lands in an unknown age or gender bucket,
because Google could not identify the user. That bucket is often the biggest one.

Report it. An analysis that quietly drops "undetermined" and then says "45–54 is
your best segment" is describing a minority of the account while sounding like it
describes all of it.

## Where it does not combine

Demographic segments do **not** combine with keyword grain — that is a Google
limitation, not a Porter one. A request for "which age group converts on this
keyword" cannot be answered; say which of the two grains you can provide.

## From reading to acting

This locates the segment. Turning it into bid adjustments, exclusions or an
audience strategy belongs to the "demographics audit" guide (`get_knowledge`).
