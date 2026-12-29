---
name: stripe-reporting
description: Answer questions about Stripe revenue - payments, gross and net volume, refunds, fees, disputes, payouts, subscriptions, MRR and churn, by product, plan, customer, country or date. Use when the user asks for Stripe results, a report, a comparison between periods or a figure from Stripe.
---

# Stripe reporting

1. Find the account: `list_accounts(connector="stripe", query="<name>")`. The same account can be listed once per company, with the same data: any connected one works. If several different accounts could match, ask which one.
2. Ask for the figures in one `query_data` call with `connector="stripe"`: `metrics`, `dimensions` and `date_range`.
3. Answer with the figure first, then the reading. Name the account and the period, and the currency of every amount.

## Pick the fields

Names work with or without the `stripe_` prefix. For anything else, search `list_fields`.

| The user says | Field |
|---|---|
| MRR, ARR | `mrr` - with `arr` |
| what moved the MRR | `net_new_mrr` - with `new_mrr` and `churned_mrr` |
| active subscriptions | `active_subscriptions` |
| payments received | `gross_volume` |
| after fees and refunds | `net_revenue` |
| refunds | `refunded_amount` - with `refund_rate` |
| transfers to the bank | `payouts_amount` |
| why they canceled | `subscription_cancellation_reason` |

## Read them right

- `mrr` and `arr` are balances, one per day. Ask for them with the `date` dimension and report the last day that has data. Without `date`, the days are added up and the figure comes out about thirty times too high.
- MRR and churn are rebuilt by Porter from the subscriptions. Say so: Stripe's own dashboard may differ a little.
- Payments, invoices and payouts run on different dates. A sale of the 30th may be paid out the next month.
- Never add amounts of different currencies.
- Porter only reads Stripe. For a refund or a change, give the user the reference and point them to the Stripe dashboard.

## Dates and failures

`date_range` is `{"preset": "last_30_days"}` or `{"from": "2026-01-01", "to": "2026-03-31"}`. To compare with the previous period, query each one. When the user gives dates, use exactly those dates and not a preset.

If a query fails, retry it once. If it fails again, remove the last field you added. When even one metric alone fails, offer to reconnect the account.

## More detail

- `references/what-data-exists.md`: what data exists
- `references/mrr-and-churn-definitions.md`: mrr and churn definitions
- `references/reconciliation-three-clocks.md`: reconciliation three clocks
- `references/connect-and-errors.md`: connect and errors
