# Devices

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

## The spread that matters

Report each device's share of spend and its CPA or ROAS against the account
baseline. The question is whether the **spread** between devices is large enough
to act on.

If mobile and desktop sit within roughly 10–15% of each other, there is no device
lever — say so and move on. Manufacturing a device recommendation out of noise
wastes the reader's attention on the one axis where most accounts are boring.

## When mobile really is worse

A materially worse mobile CPA usually is not a bidding problem. It is the page.
Check the mobile landing experience before recommending a negative mobile bid
adjustment: bidding down keeps a broken mobile funnel and just buys less of it.
See the "landing page cro" guide (`get_knowledge`).

The order matters. Fix the page, re-measure, and only then adjust bids if the gap
persists.

## Cross-device conversions

A click on mobile that converts on desktop is credited where Google can join it,
which is not always where the click happened. That makes device analysis
directionally useful and precisely wrong. Say that when recommending anything
aggressive.

## Compounding

Device modifiers stack with every other adjustment. See
the "demographics audit" guide (`get_knowledge`) on why a few large ones are safer than many.
