# Mrr and churn definitions

### Where MRR comes from

Stripe shows MRR and churn only in its Dashboard (Billing analytics) — there is no
API for them. The connector **reconstructs** a daily series from every subscription's
lifecycle (`status=all`, start, trial end, cancellation) and its **current** items and
prices, and serves it as two tables. Say "reconstructed by Porter from subscription data"
when you present it; never present it as Stripe's own number.

Definitions (these are the field descriptions in `list_fields`, condensed):

* **`stripe_mrr`** — recurring subscription items normalised to a month (yearly ÷ 12,
  weekly × 52 ÷ 12, daily × 365 ÷ 12) for subscriptions that are **active or past_due**
  (Stripe counts past_due as active until it becomes unpaid or canceled). **Excluded:**
  trials (until the trial ends), metered/usage-based items, $0 items. **Subtracted:**
  recurring coupons on the subscription. **`stripe_arr`** = MRR × 12.
* **Movements** (`stripe_new_mrr`, `stripe_expansion_mrr`, `stripe_contraction_mrr`,
  `stripe_churned_mrr`, `stripe_reactivation_mrr`) — the day's change per customer:
  never paid before → new; paying more → expansion; paying less → contraction (positive
  number); to zero → churned (positive number); back from zero after churning →
  reactivation. `stripe_net_new_mrr` = new + expansion + reactivation − contraction −
  churned = the change in MRR since the day before. `stripe_mrr_growth_rate` = today ÷
  yesterday − 1.
* **`stripe_active_subscribers`** — distinct customers with MRR > 0 at the end of the
  day; `stripe_new_subscribers`, `stripe_churned_subscribers`, `stripe_reactivated_subscribers`
  are the day's transitions.
* **`stripe_subscriber_churn_rate`** — **trailing 30 days**: customers churned in the last
  30 days ÷ (active subscribers 30 days earlier + new subscribers in those 30 days).
  **`stripe_revenue_churn_rate`** — (churned + contraction MRR over 30 days) ÷ MRR 30 days
  earlier. **`stripe_net_revenue_retention`** — (MRR 30 days earlier − churned −
  contraction + expansion + reactivation) ÷ MRR 30 days earlier. All three are empty on
  days whose denominator is 0 (a new account's first month).
* **`stripe_arpu`** = MRR ÷ active subscribers, per day. **`stripe_subscription_ltv`** =
  ARPU ÷ trailing-30-day subscriber churn rate (empty when churn is 0 — an LTV of
  "infinite" is rendered as no value, not as a huge number).

### How to ask

Account-level series — one row per day and currency on `mrr_summary_daily`:

```
query_data(accounts=[ref],
           metrics=["stripe_mrr", "stripe_arr", "stripe_net_new_mrr", "stripe_new_mrr",
                    "stripe_expansion_mrr", "stripe_contraction_mrr", "stripe_churned_mrr",
                    "stripe_active_subscribers", "stripe_arpu",
                    "stripe_subscriber_churn_rate", "stripe_net_revenue_retention"],
           dimensions=["stripe_date", "stripe_currency"],
           date_range={"preset": "last_90_days"},
           order_by=[{"field": "stripe_date", "direction": "asc"}])
```

* **MRR is a balance, not a flow.** "Current MRR" is the LAST day's row. Never sum
  `stripe_mrr` across days; a month's MRR is its last day (or the average of its days if
  the user asks for that explicitly). `stripe_mrr` DOES sum across currencies of one day
  and across products/subscriptions of one day.
* **Movements are flows.** `stripe_new_mrr`, `stripe_churned_mrr`, `stripe_net_new_mrr`
  and the subscriber transitions sum correctly across days: "new MRR in Q2" = the sum of
  the quarter's rows.
* Rates and averages (`stripe_arpu`, `stripe_subscriber_churn_rate`, `stripe_net_revenue_retention`,
  `stripe_subscription_ltv`) are **AVG**-aggregated — read them on a specific day, never
  sum them.
* Always keep `stripe_currency` as a dimension on a multi-currency account. The connector
  does not convert; a EUR and a USD row for the same day are two businesses.
* **By product or plan** → `mrr_daily` (`stripe_mrr` by `stripe_product_name` or
  `stripe_price_id`, `stripe_mrr_movement_type` to list who expanded or churned that day,
  `stripe_customer_email` / `stripe_subscription_id` for the customer). It is one row per
  day × subscription × product, so restrict the range (a day, a week) or it is large.
* **Per subscription as of the end of the range** → `subscriptions` carries
  `stripe_subscription_mrr` / `stripe_subscription_arr` (that subscription's own MRR: 0
  while trialing or after it ended, same normalisation, coupons subtracted) and
  `stripe_average_subscription_value`. Summing `stripe_subscription_mrr` over the rows
  gives the account's MRR at the window end — one number, not a series; group it by
  `stripe_subscription_plan_label`, `stripe_product_name` or `stripe_customer_email` for
  a breakdown. ARPU, churn, NRR and LTV are NOT on this table; they exist only on
  `mrr_summary_daily`. `stripe_mrr` is the daily series and never appears on
  `subscriptions` — do not mix the two in one call.
* Cost is the number of subscriptions, not the window: the series walks every
  subscription that ever existed, so a long history is cheap on a small account and slow
  on a large one regardless of the date range.

### The honest limitation vs the Stripe Dashboard

Porter's series will not match the Dashboard's MRR chart to the cent, and you should say
so before the user compares them:

* Stripe keeps no history of plan changes in the API. The connector assumes each
  subscription's **current items and prices applied for its whole lifetime**, so past
  upgrades/downgrades are placed where the data allows (start, trial end, cancellation),
  not on the day they happened. Recent movement is accurate; movement from long ago is an
  approximation.
* Coupons with an end date, one-off invoice items, prorations, usage-based (metered)
  revenue and $0 plans are out of MRR by definition here; the Dashboard applies its own
  rules to some of them.
* The Dashboard converts everything to the account's default currency at its own rates;
  Porter reports each currency natively.
* Churn is a **trailing 30-day** rate here; the Dashboard's monthly churn uses calendar
  months. Compare equal windows or expect a gap.

For an exact figure on a specific day, the Stripe Dashboard's Billing analytics is the
reference; Porter's series is for trends, breakdowns by product/customer, and blending
with marketing spend. Report the gap as a definition difference, not as a Porter bug —
offer `report_bug` only if the trend itself disagrees (a churn day the Dashboard does not show). Show the user the text and send it only if they agree.
