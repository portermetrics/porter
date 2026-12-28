# Schema product

### Schema — Shopify product actions

- `shopify.product_create` — REQUIRED `title`. Optional `body_html`, `vendor`, `product_type`, `tags`
  (comma-separated), `handle`, `status` in {active, draft, archived} (default **draft**),
  `options` `[{"name":"Size","values":["S","M"]}]`,
  `variants` `[{"price":"29.99","sku":"TEE-S","compare_at_price":"39.99","tracked":true,"option_values":[{"name":"Size","value":"S"}]}]`
  (one entry per combination; `option_values` need `options`; a single variant without
  `option_values` just prices the default variant), `images` `[{"url":"https://…jpg","alt_text":"…"}]`
  (public HTTPS URLs; for a local file, `prepare_upload(purpose="public_url", path="<file name>")` returns one), `collection_id` (manual collection), `publish` (bool).
  Returns `product{id, variants[{variant_id, inventory_item_id, sku, price}], images[{media_id,url}], …}`
  + `steps[]`, `partial_failure`, `warnings`.
- `shopify.product_update` — REQUIRED `id`. Same scalar fields (only what you pass changes; `tags`
  REPLACES the list), `variants` `[{"variant_id":"…","price":"20.00","compare_at_price":null,"sku":"…","option_values":[{"name":"Color","value":"Red"}]}]`,
  `images[]` to add, `remove_media_ids[]` (from `product_get` `images[].media_id`),
  `collections_to_join` / `collections_to_leave`.
- `shopify.product_bulk_update_status` — `status`* in {active, draft, archived} + `product_ids[]` (≤50)
  OR `collection_id` (first 50 products; `truncated=true` when there are more). Answer:
  `results[{id, ok, status, error}]`, `succeeded`, `failed`; 207 when some failed.
- `shopify.product_archive` — `id`. Sets ARCHIVED (reversible via `product_update status=active`).
- `shopify.product_get` — `id` → product with `options[]`, `variants[]` (ids for updates and inventory),
  `images[]` (media ids), `collections[]`. `shopify.product_list` — `first` (≤250), `after`, `query`,
  `sort_key` (title, created_at, updated_at, vendor, product_type, inventory_total, id, relevance), `reverse`.
- Atomic alternatives (use when editing one thing): `shopify.variant_create` (`product_id`, `price`,
  `sku`, `tracked`, `option_values`, `strategy=remove_standalone_variant` to drop the default variant),
  `shopify.variant_update` (`product_id`, `variant_id`, …), `shopify.variant_delete` (a product keeps ≥1
  variant), `shopify.product_add_media` (`product_id`, `image_url`, `alt`), `shopify.product_publish`
  (`product_id`; Online Store by default).

Prices are decimal strings ("29.99"). Ids accept numeric or `gid://shopify/...`.
