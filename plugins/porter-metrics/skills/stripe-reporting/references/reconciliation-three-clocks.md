# Reconciliation three clocks

### Three clocks, three definitions

"Revenue" in Stripe is three different numbers depending on which object you count, and
each object is dated by its own event. Porter exposes all three; pick on purpose.

| Number | Table / field | Dated by | Counts |
| --- | --- | --- | --- |
| **Gross volume** | `balance_transactions` → `stripe_gross_volume` | when the money moved through the balance | successful payments only (`stripe_reporting_category` = charge), after currency conversion, exactly as the Stripe Balance report and the Dashboard's "Gross volume" |
| **Payments** | `charges` → `stripe_payment_amount` / `stripe_captured_amount` | when the charge was created | every ATTEMPT, including failed and blocked ones (`stripe_payment_amount`), or only money actually taken (`stripe_captured_amount`) |
| **Invoiced** | `invoices` → `stripe_invoice_total` / `stripe_invoice_amount_paid` | when the invoice was created | what was billed, paid or not (`stripe_invoice_status` open / paid / void / uncollectible / draft); one-off card payments without an invoice are absent |

Consequences you will be asked about:

* A card charged at 23:50 is a charge today and a balance transaction that may post
  tomorrow. Daily totals from `charges` and `balance_transactions` differ at the edges and
  agree over a month.
* An invoice created on the 31st and paid on the 2nd is invoiced in month N and gross
  volume in month N+1. Subscription businesses see this every month.
* `stripe_payment_amount` includes declines. "How much did we sell" is
  `stripe_captured_amount` (charges) or `stripe_gross_volume` (balance); "how much did we
  try to charge" is `stripe_payment_amount`. `stripe_successful_payments` vs
  `stripe_payments` is the count version.
* Product revenue (`invoice_line_items` → `stripe_product_revenue`) is invoice-based and
  only covers invoiced sales; a store charging cards directly without invoices has product
  revenue of zero and gross volume that is not.

Never present two of these as the same metric, and never blame the data for the gap
before you have checked which clock each number is on.

### Fees → net revenue → payouts

On `balance_transactions`, read them as a waterfall:

* `stripe_gross_amount` — signed: positive for money in, negative for money out. Summing
  it over everything gives the net balance movement.
* `stripe_fees` = `stripe_stripe_fees` + `stripe_application_fees` + `stripe_tax_fees`
  (processing, Connect platform, Stripe Tax).
* `stripe_net_amount` = gross − fees, signed, per movement.
* **`stripe_net_revenue`** = payments − refunds − disputes − Stripe fees: what actually
  stays in the balance from sales. This is the "net revenue" a finance person means.
* `stripe_payouts_amount` — cash sent to the bank, dated when the payout was created
  (`stripe_payout_arrival_date` on the `payouts` table is when it lands). A payout is
  **not** revenue: it is last week's net revenue leaving the balance on Stripe's payout
  schedule, minus reserves and reversals. Payouts ≠ sales for any single week, by design.
* `stripe_available_on_date` is when a movement's funds became available — the
  Balance report's "available on" column. `stripe_date` is the movement's creation.

On `charges`, `stripe_net_payment_amount` = captured − refunded **before fees**; the
after-fee figure only exists on `balance_transactions`.

### Refunds and disputes are positive numbers

`stripe_refunded_amount`, `stripe_disputed_amount` (balance), `stripe_refund_amount`,
`stripe_succeeded_refund_amount` (refunds), `stripe_dispute_amount`,
`stripe_dispute_lost_amount` (disputes), `stripe_amount_refunded` (charges) and
`stripe_contraction_mrr` / `stripe_churned_mrr` are all **positive**. Subtract them
yourself; never add a "negative refunds" row. The only signed amounts are
`stripe_gross_amount`, `stripe_net_amount` and `stripe_adjustments_amount`.

`stripe_dispute_reversals_amount` is money that came back when a dispute was won — it
offsets `stripe_disputed_amount`, and the dispute fee stays gone either way.

### The date is the Stripe Dashboard's timezone

`stripe_date` (and the calendar dimensions derived from it) is rendered in the
**account's Dashboard timezone**, not UTC and not the user's laptop — so a day in Porter
is the same day the merchant sees in Stripe. Porter's date range is inclusive of its last
day. If a user compares against a Stripe export made in UTC, the daily rows shift by the
account's offset; monthly totals still agree. For a movement's settlement day use
`stripe_available_on_date`; for a payout's landing day, `stripe_payout_arrival_date`.

### Currency

Amounts are in the row's `stripe_currency`, major units, with Stripe's own conversion
already applied on balance transactions (`stripe_exchange_rate` shows the rate when the
presentment currency differed). Group by `stripe_currency` on any account that takes
more than one; do not sum across it.

### Before calling it a bug

1. Same table on both sides? (gross volume vs charges vs invoices is not a bug.)
2. Same clock — created vs available vs arrival?
3. Same timezone and inclusive range?
4. Same currency, and refunds subtracted rather than added?
5. `truncated` false on the result? A truncated pull under-counts by construction.

If all five hold and a specific number still disagrees with the Stripe Balance report for
the same day, offer `report_bug` with the account, date, field and both values. Show the user the text and send it only if they agree.
