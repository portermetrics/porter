# Connect and errors

### Connecting Stripe: a restricted API key, no OAuth

`connect_account(connector="stripe")` returns a Porter URL; the user opens it and pastes a
**restricted API key**. There is no Stripe consent screen. Tell them exactly what to
create, because a key with the wrong scope connects fine and then fails on the first query:

1. Stripe Dashboard → **Developers → API keys → Create restricted key** (live mode) →
   choose **Providing this key to a third-party application** → Name `Porter Metrics`,
   URL `https://portermetrics.com`, tick **Customize permissions for this key**.
2. On the permissions page set the **Core** group and the **Billing** group to **Read**
   and leave every other group on None. That covers Balance, Balance Transaction Sources,
   Charges and Refunds, Customers, Payment Disputes, Payouts, Products, Coupons, Invoices,
   Prices and Subscriptions (Billing resources can only be set at group level; Stripe's
   preset marks some groups Write — Porter never writes). Then **Create key** + 2FA.
3. Copy the `rk_live_…` key into the Porter form. Porter validates it with one
   `GET /v1/account` and stores the account id, name and mode; the key itself is never
   shown again or logged.
4. `list_accounts(connector="stripe")` then returns one account per key — a Stripe
   account is the unit, not a store or a customer. Multiple Stripe accounts = connect each
   key.

Key types: `rk_live_` reads live data; `rk_test_` (or `sk_test_`) connects the **sandbox**;
`sk_live_` works but grants everything — steer to a restricted key; `pk_` (publishable)
is rejected outright ("cannot read account data"). Existing OAuth-style connections do
not exist for this connector; "reconnect" always means "paste a key".

### Error → fix

| Symptom | Meaning | Fix |
| --- | --- | --- |
| **403** — `stripe /v1/…: 403 … missing permission …` (Stripe's message names the permission, e.g. "rak_charge_read") | The restricted key was created without that resource. The connection is fine; re-pasting the same key changes nothing, and Porter deliberately does NOT mark the account unauthorized on a 403. | Dashboard → Developers → API keys → the key → **Edit** → add Read on the named resource → Save. No reconnect needed; rerun the query. |
| **401** — invalid / expired API key | The key was **rolled, revoked or deleted** in Stripe. Porter confirms with a fresh `GET /v1/account` and marks the account unauthorized. | Create a new restricted key (same eleven Read permissions) and `connect_account(connector="stripe")` again. |
| `stripe_livemode` = 0, or numbers that look like test data | The connected key is `rk_test_` / `sk_test_`: a sandbox, not the business. | Ask for a **live** restricted key and reconnect. Sandbox data is real data for a developer — say which mode you are reading. |
| `truncated: true` and/or an `errorMessage` like `only the first N pages of <table> were read; the result is incomplete — narrow the date range` | The pull hit the per-table page cap inside the 5-minute live budget. The rows you got are real but not all of them; totals are under-counts. | Narrow the `date_range` (split by month or week), drop high-cardinality dimensions, or query a coarser table (`balance_transactions` is cheaper than `invoice_line_items`). Never present a truncated total as the total. |
| `the requested fields (…) span more than one grain; no single Stripe table serves them. Query each grain separately and join them in a blend` | Fields from two tables in one call (e.g. `stripe_gross_volume` + `stripe_payments`, or `stripe_mrr` + `stripe_invoice_total`). | Split into one `query_data` per table and join on `stripe_date` / `stripe_customer_id` in a blend, or pick the single table that answers the question (see stripe-what-data-exists). |
| `unknown field(s): …` | An id that is not in the catalog (guessed names like `stripe_revenue`, `stripe_orders`, `stripe_sales`). | `list_fields(connector="stripe", query="…")` and use the real id. |
| Empty result on a live key with data in Stripe | Usually the date: the `date_range` is applied to each table's own creation date in the Dashboard timezone; snapshot tables (`balance`, `products`, `prices`, `coupons`) ignore it. Or the wrong grain (product revenue on an account that never invoices). | Re-check the window and the table before suspecting the key; a 403 would have said so. |
| Slow queries, occasional 429 from Stripe | Every query reads Stripe live within Stripe's rate limits (100 rps live, 25 in sandbox); the connector paces and retries. | Prefer coarser tables and shorter ranges; a saved blend re-runs the same live read, it does not cache. |

The distinction that matters most: **403 = edit the key, 401 = new key.** Sending a user to
reconnect on a 403 loses ten minutes and reproduces the error.

### What Porter does NOT do with Stripe

No write actions (no refunds, no invoices, no subscription changes from Porter); no
stored history (nothing is ingested to BigQuery — every dashboard load re-reads Stripe);
no Connect platform roll-ups (each connected account is one Stripe account; a platform's
connected accounts need their own keys). If the user needs one of these, say so and use
`request_feature` rather than improvising an action that does not exist.
