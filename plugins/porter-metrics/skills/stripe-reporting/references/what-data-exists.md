# What data exists

### Stripe in Porter is fifteen tables behind one field list

`list_fields(connector="stripe")` returns one flat catalog of `stripe_*` ids, but the
connector serves them from **fifteen tables (grains)**, and every `query_data` call is
answered by exactly ONE of them. `list_fields` does not show which table a field
belongs to — the table below is the map, so pick the table first and the fields second.
Shared keys (`stripe_date`, `stripe_currency`, `stripe_customer_id`,
`stripe_customer_email`, `stripe_product_id`, `stripe_product_name`, `stripe_charge_id`,
`stripe_invoice_id`, `stripe_subscription_id`, `stripe_livemode`, the calendar
dimensions `stripe_year_month` / `stripe_week` / `stripe_day_of_week` / `stripe_hour`…)
exist on several tables and combine with any of them.

The account ref comes from `list_accounts(connector="stripe")` (one account per
connected key, `acct_…`); send it verbatim to `query_data`. There are no Stripe write
actions — this connector is read-only.

| Table (`category`) | One row per… | Answers |
| --- | --- | --- |
| `balance_transactions` | movement of money through the Stripe balance (payment, refund, dispute, fee, payout, adjustment) | **The finance truth.** Gross volume, fees, net revenue, refunds, disputes, payouts, as the Stripe Balance report shows them. `stripe_gross_volume`, `stripe_fees`, `stripe_stripe_fees`, `stripe_net_revenue`, `stripe_refunded_amount`, `stripe_disputed_amount`, `stripe_payouts_amount`, `stripe_available_on_date`, `stripe_reporting_category` |
| `charges` | payment attempt | Payment analytics: success/failure, card brand/funding/country/wallet, Radar risk, and whether the payer is a **New or Returning** customer. `stripe_payments`, `stripe_successful_payments`, `stripe_failed_payments`, `stripe_payment_success_rate`, `stripe_payment_amount`, `stripe_captured_amount`, `stripe_card_brand`, `stripe_card_country`, `stripe_outcome_risk_level`, `stripe_risk_score`, `stripe_failure_code`, `stripe_customer_type`, `stripe_new_customer_payment_amount`, `stripe_returning_customer_payment_amount` |
| `refunds` | refund issued against a charge | `stripe_refunds`, `stripe_refund_amount`, `stripe_succeeded_refund_amount`, `stripe_refund_reason`, `stripe_refund_status` |
| `disputes` | dispute (chargeback) or inquiry | `stripe_disputes`, `stripe_dispute_amount`, `stripe_disputes_won`, `stripe_disputes_lost`, `stripe_disputes_open`, `stripe_dispute_win_rate`, `stripe_dispute_reason`, `stripe_evidence_due_by` |
| `payouts` | payout from the balance to the bank | Cash actually sent to the bank. `stripe_payouts`, `stripe_payout_amount`, `stripe_paid_payout_amount`, `stripe_payout_status`, `stripe_payout_arrival_date` |
| `customers` | customer who paid or was created in the range | Customer counts and lifetime figures (bounded by the connector's lookback window). `stripe_customers`, `stripe_new_customers`, `stripe_customer_total_spent`, `stripe_customer_lifetime_value`, `stripe_customer_country`, `stripe_has_active_subscription`, `stripe_delinquent_customers` |
| `invoices` | invoice created in the range | Billing and collections: totals, status, aging. `stripe_invoices`, `stripe_invoice_total`, `stripe_invoice_amount_paid`, `stripe_invoice_amount_remaining`, `stripe_paid_invoices`, `stripe_open_invoices`, `stripe_invoice_collection_rate`, `stripe_invoice_overdue_amount`, `stripe_invoice_aging_bucket`, `stripe_invoice_status`, `stripe_invoice_billing_reason` |
| `invoice_line_items` | line of every invoice in the range | **Revenue by product / price / subscription item.** `stripe_product_revenue`, `stripe_product_units_sold`, `stripe_line_item_amount`, `stripe_line_item_quantity`, `stripe_product_name`, `stripe_price_id` |
| `subscriptions` | subscription whose lifetime overlaps the range | Subscription inventory and lifecycle: `stripe_subscriptions`, `stripe_active_subscriptions`, `stripe_trialing_subscriptions`, `stripe_past_due_subscriptions`, `stripe_canceled_subscriptions`, `stripe_new_subscriptions`, `stripe_churned_subscriptions`, `stripe_trial_conversion_rate`, `stripe_subscription_status`, `stripe_subscription_plan_label`, `stripe_price_interval`, plus each subscription's own `stripe_subscription_mrr` / `stripe_subscription_arr` as of the end of the range |
| `mrr_summary_daily` | day × currency | **MRR, ARR, new/expansion/contraction/churned/reactivation MRR, active subscribers, ARPU, subscriber & revenue churn rate, NRR, LTV** — `stripe_mrr`, `stripe_arr`, `stripe_net_new_mrr`, `stripe_active_subscribers`, `stripe_arpu`, `stripe_subscriber_churn_rate`, `stripe_revenue_churn_rate`, `stripe_net_revenue_retention`, `stripe_subscription_ltv` |
| `mrr_daily` | day × subscription × product | MRR broken down by product or customer, with `stripe_mrr_movement_type` (new, expansion, contraction, churn, reactivation, none) |
| `products`, `prices`, `coupons` | catalog object | Snapshots of the catalog as of now (`stripe_products`, `stripe_price_unit_amount`, `stripe_price_monthly_amount`, `stripe_coupon_percent_off`, `stripe_coupon_times_redeemed`…). **Ignore the date range.** |
| `balance` | currency | Current balance snapshot: `stripe_available_balance`, `stripe_pending_balance`, `stripe_instant_available_balance`. **Ignores the date range.** |

Routing by question:

* "How much did we make / process / earn?" → `balance_transactions` (`stripe_gross_volume`,
  `stripe_net_revenue`). Not `charges`, not `invoices` — see the reconciliation skill for why.
* "Payment success rate, declines, card brands, risk, new vs returning buyers" → `charges`.
* "Revenue by product" → `invoice_line_items` (`stripe_product_revenue` by `stripe_product_name`).
  Charges do not know the product; `stripe_description` is free text.
* "MRR / ARR / churn / ARPU / LTV / NRR" → `mrr_summary_daily` by `stripe_date` +
  `stripe_currency`; by product or customer → `mrr_daily`. Never derive MRR from charges.
* "How many subscriptions / trials / cancellations" → `subscriptions`.
* "What did the bank receive?" → `payouts`. "What can we pay out now?" → `balance`.

### The one-grain rule

Fields from two tables in one call fail with
`the requested fields (…) span more than one grain; no single Stripe table serves them.
Query each grain separately and join them in a blend`. The connector refuses on purpose:
the alternative is a cross product that looks like data. So `stripe_gross_volume` +
`stripe_payments` is two calls (balance vs charges), and "revenue and refunds by day" is
either ONE call on `balance_transactions` (`stripe_gross_volume` + `stripe_refunded_amount`)
or two calls (`charges` + `refunds`) joined on `stripe_date` in a blend. When a request
mixes grains, split it — do not drop fields silently, and say which table each number
came from. `unknown field(s): …` means an id that is not in `list_fields`; re-check the
name (no guessing `stripe_revenue`, `stripe_sales`, `stripe_orders` — they do not exist).

Two MRR fields, two grains: `stripe_mrr` (with `stripe_arr`, `stripe_arpu`,
`stripe_subscriber_churn_rate`, `stripe_subscription_ltv` and the subscriber counts) is
the account's **daily series** on `mrr_summary_daily` — `stripe_mrr` by `stripe_date`
returns one row per day. `stripe_subscription_mrr` / `stripe_subscription_arr` is **one
subscription's** MRR as of the end of the range, on `subscriptions` — sum it across rows
for the account's MRR at that moment, or group it by `stripe_subscription_plan_label` or
`stripe_customer_email` for a breakdown. The two do not combine in one call.

### Reading the numbers

* **Money is in major units of the row's currency** (`10.50`, not `1050`). A
  multi-currency account returns one row per currency, so **always group amounts by
  `stripe_currency`** — Porter will happily add EUR to USD if you do not.
* The `date_range` applies to each table's own date: charge/refund/dispute/payout/balance
  transaction `created`, invoice creation, subscription creation (with the row's status
  and MRR as Stripe returns them NOW), customer creation-or-payment. Snapshot tables
  (`balance`, `products`, `prices`, `coupons`) ignore it entirely.
* Count metrics (`stripe_payments`, `stripe_refunds`, `stripe_invoices`, `stripe_transactions`…)
  are 1 per row — sum them. Rate metrics (`stripe_payment_success_rate`, `stripe_refund_rate`,
  `stripe_dispute_win_rate`, `stripe_fee_rate`) are unweighted averages across rows; for
  an exact rate divide the two sums yourself (fees ÷ gross volume, refunded ÷ successful).
* `stripe_livemode` = 0 means a sandbox key: the numbers are test data, not the business.
* Every query re-reads Stripe live (nothing is stored), so a wide range on a busy account
  is slow and may come back `truncated` — narrow the range or split by month.
