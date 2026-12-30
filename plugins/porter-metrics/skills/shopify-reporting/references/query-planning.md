# Query planning

### Two sources for Shopify numbers — pick on purpose

- `query_data` on the `shopify` connector: Porter's **ingested** history (orders, line items,
  customers, UTMs), cross-connector blends, hosted reports and schedules. Use it for anything you
  will chart, blend with ads spend, or export.
- `read_action(action="shopify.analytics_query", params={"query": "FROM sales SHOW …"})`: **live**
  ShopifyQL against the store — the exact numbers of the Shopify admin reports, including datasets
  Porter does not ingest (`sessions`, `fulfillments`, `inventory`, `discounts`, `returns`, `payments`,
  `campaign_sales`). Use it to answer "what does my Shopify dashboard say" or to reconcile. Needs the
  `read_reports` scope on the store.

### ShopifyQL breaks down with `GROUP BY` — a bare `BY` is a 400

The grammar is `FROM` a schema and `SHOW` its metrics, then, in this order and only if needed:
`WHERE`, `GROUP BY` or `TIMESERIES`, `SINCE` with `UNTIL`, `ORDER BY` and `LIMIT`. There is no bare `BY` clause: `FROM sales SHOW net_quantity
**BY** product_title SINCE -7d UNTIL today` fails with HTTP 400 on every dimension and every
window, while the same query without the clause answers fine — which reads like "grouping is
broken" and is a keyword away from working.

```
FROM sales SHOW net_quantity GROUP BY product_title SINCE -7d UNTIL today ORDER BY net_quantity DESC
FROM sales SHOW orders, net_sales TIMESERIES day SINCE -30d UNTIL today
```

Group with `GROUP BY` and the dimension; break time down with `TIMESERIES day`, `week` or `month`, not with
`GROUP BY` on a date.

### The three sales metrics are not interchangeable — and `sales` is NOT gross sales

Canonical ids, from `list_fields(connector="shopify")`:

| Porter field id | Shopify report column | Definition |
| --- | --- | --- |
| `shopify_orders` | Orders | count of orders |
| `shopify_gross_sales_order` | Gross sales | price x quantity, BEFORE taxes, shipping, discounts and returns |
| `shopify_net_sales_order` | Net sales | gross − discounts − returns |
| `shopify_total_sales_order` | Total sales | net + taxes + shipping |
| `shopify_discounts_order`, `shopify_returns_order`, `shopify_tax_order`, `shopify_shipping_order` | Discounts / Returns / Tax / Shipping | the four adjustments |

The identity holds exactly in Porter: `total = gross − discounts −
returns + taxes + shipping`. Check it before blaming the data.

**The unprefixed names are blend fields, not Shopify's.** `orders`, `sales`,
`gross_sales`, `net_sales` come from Porter's cross-connector blend catalog. They do
resolve on a Shopify account, but `sales` maps to **Total Sales** — so reconciling
`sales` against Shopify's `gross_sales` is guaranteed to look wrong. For any number
you will compare against the Shopify admin, always use the `shopify_*` ids.

### Match the window before comparing with Shopify's analytics

`{"preset": "last_30_days"}` resolves to **today−30 … today−1**: it **excludes today**
(same for `last_7_days`, which is today−7 … today−1). ShopifyQL `SINCE -30d UNTIL
today` **includes** today — 31 days against Porter's 30, i.e. a whole extra day of
orders on Shopify's side. Never compare a Porter preset with a ShopifyQL trailing
window. Pin both sides to explicit dates:

```
query_data(accounts=[ref], metrics=["shopify_orders","shopify_gross_sales_order"],
           date_range={"from":"2026-06-29","to":"2026-07-28"})
read_action(action="shopify.analytics_query",
               params={"query": "FROM sales SHOW orders, gross_sales SINCE 2026-06-29 UNTIL 2026-07-28"})
```

Then compare like for like: `shopify_gross_sales_order` ↔ ShopifyQL `gross_sales`,
`shopify_net_sales_order` ↔ `net_sales`, `shopify_total_sales_order` ↔ `total_sales`.

### Read `data_freshness` and `warnings` before calling it a bug

Every `query_data` response carries `data_freshness.coverageUntil` (last day ingested)
and `lastRefreshed`. Shopify ingestion advances **on demand**, not on a schedule: if
`coverageUntil` is earlier than your `to`, the tail of the window is not ingested
yet and every total reads low — lag, not a wrong number. A range ending today also
returns a `warnings` entry saying the current day may be incomplete; never reconcile a
window that includes today. And check `status` from `list_accounts`: `"available"` means
authorized but never queried, so there may be little or no history yet.

**`coverageUntil` says nothing about the MIDDLE of the range.** It is the last day
ingested, not a certificate that every earlier day is there — history can have holes,
and a fresh `coverageUntil` sits happily on top of them. Before reconciling any past
period, group on `shopify_date` and count the rows: fewer rows than days in the window
means missing days, and the total is low by exactly those days. If a `shopify_date`
breakdown returns **0 rows while the same window without dimensions returns a non-zero
total**, that is a hole in the ingested history, not an empty store. Report it with the
list of missing dates — re-querying will not fill them.

### Three more legitimate reasons the two sides differ

Rule these out before escalating — all three change what is counted, they are not bugs:
* **Channel / POS.** Porter returns every channel mixed. Split by
  `shopify_order_channel` or `shopify_order_source_name` (`pos`, `web`, …) and check
  whether the Shopify report you compare against is filtered to one channel.
* **Currency.** Multi-currency stores: break down by `shopify_order_currency_code`
  before comparing a single total.
* **Refunds recorded after the sale (known limitation).** A refund lands days or weeks
  after the order, but ingestion writes the day the sale happened and never re-reads
  days already written, so the refund never reaches the original day. For past periods
  Porter's **net** and **total** sales stay HIGHER than Shopify's and
  `shopify_returns_order` reads low. A backfill fixes the range once, then it drifts
  again — report it instead of re-querying.

### If the numbers still disagree

Offer `report_bug`, show the user the text and send it only if they agree. Include: both windows as explicit `from`/`to`, the exact `shopify_*`
field ids used, both figures side by side, and `data_freshness.coverageUntil`. Without
those four it cannot be told apart from a window or metric-naming mismatch.
