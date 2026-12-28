# Campaign types and bidding

### Campaign types and bid strategies (Microsoft Ads)

**`campaign_type`** (fixed at create):
- `Search` — keyword-targeted text/RSA ads (the default search campaign).
- `Shopping` — product ads (needs a Merchant Center store; out of the connector's
  first-try scope).
- `Audience` — native/display audience ads.
- `DynamicSearchAds` — auto-targeted from your site, no keywords.
- `PerformanceMax` — cross-channel automated.
- `Hotel` — hotel ads.

For a standard keyword + RSA campaign use `Search`.

**`bid_strategy_type`** (campaign-level; the ad group can override a subset):
- `EnhancedCpc` — manual bids, auto-adjusted toward conversions.
- `ManualCpc` — you set CPC bids.
- `MaxClicks` — maximise clicks within budget.
- `MaxConversions` — maximise conversions (needs conversion tracking).
- `MaxConversionValue` — maximise conversion value.
- `TargetCpa` — hit a target cost per acquisition.
- `TargetRoas` — hit a target return on ad spend.
- `TargetImpressionShare` — bid for a target impression share.

Note: since Aug 2025 Microsoft silently consolidates `TargetCpa` → `MaxConversions`
and `TargetRoas` → `MaxConversionValue` on new campaigns, carrying the target value
over. `MaxConversions`/`MaxConversionValue`/`TargetCpa`/`TargetRoas` all need
conversion tracking configured on the account.
