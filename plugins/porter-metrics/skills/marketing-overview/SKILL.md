---
name: marketing-overview
description: Build a cross-channel marketing report - ad spend, website sessions, orders and revenue against the previous period, by channel and without counting a sale twice. Use for a weekly or monthly marketing summary, total ROAS, or any question that joins ads, analytics, store and CRM.
---

# Marketing: overview

1. Agree on the period and the sources: ad platforms for spend, Google Analytics 4 for sessions, the store or the CRM for sales. One query per source.
2. Take the previous period of the same length, with the same days of the week when the period is short.
3. Total sales come from the store or the CRM. The sales each ad platform claims go in a separate table, by channel: the same sale can appear in several, so never add them up.
4. Overall return = store revenue / total ad spend. Channel ROAS uses what that platform claims, and is only comparable with itself over time.
5. Check the currency and the time zone of every account before adding or comparing.
6. Start the answer with what changed and why, then the tables. Say which source was missing.

| Figure | Fields |
|---|---|
| Ad spend | `cost_micros` (Google, already in currency), `spend` (Meta, TikTok), `costInLocalCurrency` (LinkedIn), `Spend` (Microsoft) |
| Traffic | `sessions` by `sessionDefaultChannelGroup` in Google Analytics 4 |
| Sales | the store's orders and net sales; closed deals in HubSpot; charges in Stripe |

Every `query_data` call names its `connector`. The same account can be listed once per company, with the same data: any connected one works. When one source fails, show the others and say which one is missing.
