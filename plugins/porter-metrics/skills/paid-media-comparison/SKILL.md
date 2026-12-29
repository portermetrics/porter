---
name: paid-media-comparison
description: Compare Google Ads, Meta Ads, TikTok Ads, LinkedIn Ads and Microsoft Ads, check budget pacing and propose how to move budget. Use for questions about several ad platforms, total ad spend or a cross-channel report.
---

# Paid Media: comparison

1. Agree on the channels, the period and which conversion counts on each platform. One query per platform.
2. Check the currency of every account. Never add different currencies.
3. Compute CPA and ROAS from the totals of each channel.
4. Each platform claims its own conversions, so the same sale may be counted twice. Say it, and use a neutral source, such as the store or the CRM, when the user has one.
5. Pacing: spend to date / days passed x days of the month, against the budget the user gives.
6. Before proposing to move budget, check that the winner can take it: impression share on search, frequency on social.

| Figure | Fields |
|---|---|
| Spend | `cost_micros` (Google, already in currency), `spend` (Meta, TikTok), `costInLocalCurrency` (LinkedIn), `Spend` (Microsoft) |
| Clicks | `clicks`; `inline_link_clicks` on Meta; `Clicks` on Microsoft |
| Conversions | `conversions` (Google), the action the campaign optimizes for (Meta), `conversion` (TikTok), `Conversions` (Microsoft) |

Every `query_data` call names its `connector`. The same account can be listed once per company, with the same data: any connected one works. When one source fails, show the others and say which one is missing.
