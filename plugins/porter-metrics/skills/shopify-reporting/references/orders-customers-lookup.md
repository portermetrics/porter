# Orders customers lookup

### Orders

- `shopify.order_get(name="#1422")` — pass the name exactly as the admin shows it (prefixes like
  `EB-1022` are fine; a bare number gets `#`). Or `id`. Returns totals, `line_items[]`
  (`variant_id`, `sku`, `quantity`, `unit_price`), `shipping_address`, `fulfillments[].tracking[]`.
- `shopify.order_list(query=…)` newest first, `first` ≤ 250, `after` for the next page, `total_count`.
  Query fields: `financial_status:paid|pending|refunded`, `fulfillment_status:unfulfilled|shipped|fulfilled`,
  `status:open|closed|cancelled`, `created_at:>'2026-08-01'`, `updated_at`, `email:jane@x.com`,
  `customer_id:123`, `tag:vip`, `sku:ABC`, `name:#1422`, `channel:pos`; combine with AND / OR / NOT.
- **60-day window**: the `read_orders` scope only returns orders from the last 60 days; older ones need
  the `read_all_orders` scope on the store's token — say so instead of reporting "no orders".

### Customers

- `shopify.customer_list(query=…)` — Search by field, never a bare name (Shopify matches
  addresses and notes too): `first_name:Jane OR last_name:Jane`, `email:"jane@x.com"`, `tag:vip`,
  `country:CO`, `orders_count:>5`, `total_spent:>100`, `order_date:>'2026-01-01'` (last order),
  `last_abandoned_order_date`. Returns `number_of_orders`, `amount_spent`, `email`, `phone`, `state`.
- `shopify.customer_get(id)` adds `addresses[]` and `last_order`.

### Writes

There are no typed order/customer write actions — the same boundary as Shopify's own MCP. To tag,
edit, cancel or close an order, or create/update a customer, use `shopify.graphql_mutation` with the
Admin API mutation (`tagsAdd`, `orderUpdate`, `orderCancel`, `orderClose`, `customerCreate`,
`customerUpdate`, `draftOrderCreate`), after confirming with the user; the store's token needs
`write_orders` / `write_customers`. Refunds are blocked on purpose.
