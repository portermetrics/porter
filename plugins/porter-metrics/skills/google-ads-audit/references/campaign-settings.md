# Campaign settings hygiene

**What you deliver:** a per-campaign pass/fail on two settings that quietly spend
money, each with the exact place to change it.

## Setting 1 — location targeting

Google's default is **"Presence or interest"**: the ad can serve to someone who is
not in the target area but has shown interest in it. For a local service business
that is spend on people who can never buy.

Read `positive_geo_target_type` per campaign via
`execute_action("google_ads.campaign_list", …)` — it is a **setting**, not a
metric, so it does not exist in `query_data`.

When it is set to "Presence or interest", quantify the damage: segment spend by
the user's actual location and report how much went outside the target market.
See `geography-segmentation` in the google-ads-reporting skill. A finding with a dollar figure gets
changed; a finding that says "this setting is not best practice" does not.

## Setting 2 — Search Partners and the Display Network

A Search campaign with the Display Network left ON is two very different auctions
sharing one budget, and the Display half almost always converts far worse.

Read `network_settings` (`target_search_network`, `target_content_network`,
`target_partner_search_network`) from the same connector action. Then confirm the
consequence from performance: segment by `google_ads_ad_network_type` and show
what the partner and display slices actually cost and returned.

## Why both halves matter

The setting alone tells you it is misconfigured. The segmented spend tells you
whether it is costing anything. Report both — a wrong setting on a campaign
spending $12 a month is not the finding to lead with.
