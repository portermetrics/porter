# Cost per conversion action

**What you deliver:** a fully-loaded CPA per conversion action per campaign, and
the campaigns whose real driver contradicts their name.

## Why Google does not give you this

Google reports one blended cost per conversion across all primary actions. A
campaign showing a $45 CPA might be producing $18 newsletter signups and $260
booked demos in a mix — and the blended number hides both.

## The computation

Pull conversions segmented by `google_ads_conversion_action_name` × campaign,
plus campaign spend in a second query (Google rejects cost alongside a
conversion segment). Then per action: **campaign spend ÷ that action's
conversions**.

## The rule that must not be broken

**These CPAs are fully loaded and are NOT additive.** Each divides the campaign's
*whole* spend by *one* action's conversions, because the spend cannot be
attributed between actions. So a campaign can show "$50 per call and $30 per
form" and both are correct — they do not sum, and they do not average.

Say this in the output. A reader who adds them concludes the campaign costs $80
per conversion, which is false.

## The finding worth leading with

When a campaign named for one goal is actually driving another — "Acme_Demo_SEM"
producing overwhelmingly newsletter signups — that is a targeting or tracking
mismatch worth more than the CPA numbers themselves.

Budget moves belong to `references/spend-allocation.md`; whether the actions are
set up correctly at all belongs to `references/conversion-tracking.md`.
