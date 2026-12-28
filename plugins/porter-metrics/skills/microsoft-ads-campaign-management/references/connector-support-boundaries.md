# Connector support boundaries

### Supported Microsoft Ads actions (connector `microsoft-ads`)

**Full CRUD on the search hierarchy** — each noun has create / update / delete / list:
- `microsoft_ads.campaign_*` — Search campaigns (also Shopping / Audience /
  DynamicSearchAds / PerformanceMax / Hotel types; the connector's create flow is
  tuned for Search).
- `microsoft_ads.adgroup_*` — ad groups within a campaign.
- `microsoft_ads.ad_*` — Responsive Search Ads (RSA).
- `microsoft_ads.keyword_*` — keywords on an ad group (Broad / Phrase / Exact).
- `microsoft_ads.account_list` — Search Accounts (discovery).
- `microsoft_ads.reporting_submit` + `microsoft_ads.reporting_poll` — async performance
  reports (submit returns a `ReportRequestId`; poll until `Success`, then download).

**Verb → HTTP mapping** (handled for you, but explains the action set): create is a
POST, update is a PUT, delete is a real DELETE, list is a POST `QueryBy...`.

**Out of scope today** (escalate / do manually): image & multimedia ad assets,
audience targeting/criteria, shopping product feeds (Merchant Center linking),
ad extensions, and conversion-goal setup. Stick to Search + RSA + keywords for a
first-try campaign. Call `list_actions(task="microsoft-ads")` to confirm the current
action set before assuming something is missing.
