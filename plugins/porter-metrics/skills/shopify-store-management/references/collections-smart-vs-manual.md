# Collections smart vs manual

### Shopify collections

Two kinds, chosen at creation and NOT convertible afterwards:

- **Automated (smart)** — products join by rules. `shopify.collection_create` with
  `rule_set={"applied_disjunctively": false, "rules": [{"column": "tag", "relation": "equals", "condition": "summer"}]}`.
  `applied_disjunctively=false` = ALL rules must match (AND), `true` = ANY (OR). Columns: `tag`, `title`,
  `type`, `vendor`, `variant_price`, `variant_compare_at_price`, `variant_inventory`, `variant_title`,
  `variant_weight`, `is_price_reduced`. Relations: `equals`, `not_equals`, `contains`, `not_contains`,
  `starts_with`, `ends_with`, `greater_than`, `less_than`. You cannot add products by hand to an
  automated collection — `collection_add_products` fails on it; change the rules instead.
- **Manual** — you pick the products: `shopify.collection_create` with `product_ids=[…]`, then
  `shopify.collection_add_products(collection_id, product_ids)` to add more (fails if a product is
  already in it). `product_ids` and `rule_set` are mutually exclusive.

Both take `title`*, `body_html`, `image_url` (public HTTPS), `sort_order` (`manual`, `best_selling`,
`alpha_asc`, `alpha_desc`, `price_asc`, `price_desc`, `created`, `created_desc`) and `publish`
(default **true** — Shopify leaves new collections hidden otherwise, which is never what the user means;
pass `publish=false` only if they said "hidden" / "draft").

`shopify.collection_update(id, …)` edits title / description / image / sort order / `rule_set`
(replaces ALL rules). `shopify.collection_list` (`query` like `collection_type:smart`, `title:sale*`,
`product_id:123`) and `shopify.collection_get` (rules + first page of products) — both report
`is_smart` so you know which kind you are dealing with. `products_count` right after a write can lag:
Shopify counts asynchronously.
