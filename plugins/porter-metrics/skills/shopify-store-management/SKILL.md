---
name: shopify-store-management
description: Create and edit Shopify products, variants, collections, discounts, pages and stock. Use when the user wants to change something in their Shopify store.
---

# Shopify: store management

Covers products, variants, collections, discounts, pages and stock.

1. Find the account with `list_accounts(connector="shopify")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `shopify.product_list`, `shopify.inventory_list` |
| Change | `shopify.product_create`, `shopify.product_update`, `shopify.variant_update`, `shopify.collection_create`, `shopify.discount_create`, `shopify.inventory_set`, `shopify.page_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Create products as drafts. Publishing them is a separate step the user approves.
- Read the product before editing it, and change only what was asked.
- For stock, send the quantity you read together with the new one, so a sale in between is not overwritten.
- Before a change to several products, show how many and which.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/write-master-flow.md`: write master flow
- `references/schema-product.md`: schema product
- `references/schema-page.md`: schema page
- `references/collections-smart-vs-manual.md`: collections smart vs manual
- `references/inventory-set-with-compare.md`: inventory set with compare
- `references/discount-scoping.md`: discount scoping
- `references/graphql-passthrough.md`: graphql passthrough
- `references/connector-support-boundaries.md`: connector support boundaries
