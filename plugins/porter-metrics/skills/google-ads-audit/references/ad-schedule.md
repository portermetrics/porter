# Ad schedule and dayparting

**What you deliver:** the day × hour grid with its efficiency, and the specific
bid adjustments that follow.

## The pull

`query_data` with `google_ads_segments_day_of_week` and
`google_ads_segments_hour`, plus cost, clicks, conversions and conversion value.
Pull a window long enough that each cell has volume — a single week gives 168
cells and almost none of them will be judgeable.

## Reading it

Compute CPA or ROAS per cell against the account's own average. Then apply the
volume gate ruthlessly: **most cells will not have enough conversions to judge**,
and a 3am slot with one lucky conversion is not an insight.

Roll up to the level where the signal survives: day of week almost always has
enough volume; hour of day usually needs to be bucketed into parts of the day.
Say which grain you judged at.

## Recommending

A bid adjustment is a multiplier on an already-working bid, so it compounds any
error underneath it. Recommend one only when:

- the slot has enough conversions to be real, and
- the gap against the account average is material, and
- the pattern holds across weeks rather than being one spike.

Dayparting *off* — turning hours off entirely — is a bigger claim than a negative
bid adjustment. Reserve it for slots with real spend and genuinely zero return.

Watch the account time zone. Hour-of-day is reported in the account's zone, not
the user's, and a report that shifts every finding by five hours is worse than no
report.
