# Catalog

### Catalog ads — the deltas over a SALES campaign

`facebook_ads_build` has no catalog: build catalog ads with the single actions, one write at a
time, and never tell the user they are "Ads Manager only".

1. **Find the catalog and its product set** (read-only):
   `facebook_ads.object_read` with `object_id: "act_<account>"` and
   `fields: "business{id,name,owned_product_catalogs{id,name,product_sets{id,name,product_count}}}"`.
   A catalog shared with the Business but not owned by it is not listed: ask the user for its id.
2. **Campaign**: the SALES campaign of `references/sales.md` plus
   `promoted_object_product_catalog_id: "<catalog_id>"`. Budget as in `budgets` in the facebook-ads-campaign-editing skill.
3. **Ad set**: the SALES ad set (pixel + `PURCHASE`) plus `promoted_object_product_set_id`
   (`references/params-ad-set.md`) and `targeting_advantage_audience: 1`. A catalog sales ad set
   always refuses manual targeting (1870197), so send `1` from the start (keep `age_max` 65 or
   omit it) and say in the plan that Meta will use Advantage+ audience.
4. **Ad**: `product_set_id` (the same set) + `page_id`, product placeholders in the texts, and a
   cover card in `child_attachments` if the brief wants one (`references/params-ad.md`).
5. **Duplicate / replicate a catalog ad**: `facebook_ads.ad_duplicate` (`references/buttons.md`
   explains replicating an ad); the copy keeps the product set and the cover.

If Meta rejects a step, recover with `error-codes` in the facebook-ads-troubleshooting skill. A rejection (an account
restriction included) is about that account, never a reason to say catalog ads are unsupported.
