# Inventory set with compare

### Shopify inventory

1. `shopify.inventory_list(product_id=…)` (or `variant_id=…`) → one row per variant × location:
   `variant_id`, `variant_title`, `sku`, `inventory_item_id`, `location_id`, `location_name`, `tracked`,
   `available`, `committed`, `on_hand`. `tracked=false` means Shopify does not manage stock for that
   variant: set `tracked=true` via `shopify.variant_update` before setting quantities.
2. `shopify.inventory_set(inventory_item_id, location_id, quantity, compare_quantity=<the available you
   just read>, reason)` — sets the **absolute** available quantity. "Add 10" means read `available`,
   then set `available + 10` with `compare_quantity=available`. `reason`: `correction` (default),
   `received`, `restock`, `shrinkage`, `damaged`, `cycle_count_available`, `promotion`, `other`.
3. A 422 with `CHANGE_FROM_QUANTITY_STALE` means stock changed between your read and your write
   (an order came in): re-read with `inventory_list` and set again with the new `compare_quantity`.
   Retries are safe — every call carries an idempotency key.

There is no delta action any more: the compare-and-set write IS the safe delta.
Locations: `shopify.location_list` when the store has several.
