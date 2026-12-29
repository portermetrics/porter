---
name: hubspot-reporting
description: Answer questions about HubSpot CRM - deals, pipeline value, stages, win rate, owners, contacts, companies and lead sources, by owner, stage, source or date. Use when the user asks for HubSpot results, a report, a comparison between periods or a figure from HubSpot.
---

# HubSpot reporting

1. Find the account: `list_accounts(connector="hubspot", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="hubspot"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `hubspot_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| deal value | `deal_amount` - `deal_amount_in_home_currency` when there are several currencies |
| deals | `total_deals` |
| won and lost | `deal_amount_closed_won` - with `deal_amount_closed_lost` |
| stage and pipeline | `deal_stage` - with `deal_pipeline` |
| owner | `deal_owner` |
| days to close | `deal_days_to_close` |
| where contacts come from | `contact_analytics_source` |
| new contacts | `total_contacts` - with `contact_create_date` |
| why it was lost | `deal_closed_lost_reason` |

## Read them right

- Choose the date that answers the question: `deal_create_date` for new pipeline, `deal_close_date` for won deals.
- An open deal has an expected close date. If it is in the past, the deal is out of date, not won.
- Pipelines have their own stages: never compare stages of different pipelines.
- Contacts are personal data. Show only the fields the question needs.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.
