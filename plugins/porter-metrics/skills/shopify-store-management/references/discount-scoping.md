# Discount scoping

### Shopify discount codes — `shopify.discount_create`

Required: `title` (admin name), `code` (what customers type; must be unique), `value_type`
(`percentage` | `fixed_amount`), `value` (`20` means 20 % or 20 in the shop's currency — never `0.2`,
never negative).

Scope (pick one, or none for every product):
- `product_ids=[…]` up to 50 products — look them up with `shopify.product_list` first; never invent ids.
- `collection_ids=[…]` for a whole collection (the way to cover more than 50 products). Do NOT create a
  collection just to scope a discount when the user named products.

Audience: default is every customer. `customer_segments=["VIP Customers"]` uses the store's own
segment NAMES (case-insensitive); an unknown name answers 404 with `known_segments` — show them to the
user instead of guessing. Segments are merchant-defined: there is no built-in "new customers".

Thresholds: `minimum_purchase_amount="50"` (subtotal) OR `minimum_quantity=2` — not both.
Dates/limits: `starts_at` (ISO 8601 — pass now for "active right away"; Shopify does not default it),
`ends_at`, `usage_limit`, `once_per_customer`.

Confirm two things with the user before creating: when it starts and who can use it. The answer
carries `discount_id`, `code`, `status` (ACTIVE / SCHEDULED / EXPIRED).
