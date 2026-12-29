---
name: facebook-ads-campaign-editing
description: Find and change existing Facebook and Instagram campaigns, ad sets and ads - list them with their status, change budgets, rename, pause, activate, duplicate or delete. Use when the user wants to edit, pause, scale or look up something that already exists in their Facebook ad account.
---

# Edit existing Facebook campaigns

1. **Account**: `list_accounts(connector="facebook-ads", query="<name>")`.
2. **Find the object** with a read action:
   `facebook_ads.campaign_list` with `{"filtering": "[{\"field\":\"name\",\"operator\":\"CONTAIN\",\"value\":\"part of the name\"}]", "fields": "id,name,status,effective_status,objective,daily_budget,lifetime_budget", "limit": 100}`. Leave `effective_status` out to include paused ones.
3. **Locate the budget.** `daily_budget` on the campaign means campaign budget. If it is missing, list the ad sets: `facebook_ads.adset_list` with `{"parent_id": "<campaign id>", "fields": "id,name,status,daily_budget,lifetime_budget"}`.
4. **Confirm and change.** Say what changes, from which value to which. When the user already confirmed that exact change, go ahead.

| Change | Action | Params |
|---|---|---|
| Campaign budget | `facebook_ads.campaign_update` | `campaign_id` and `daily_budget_amount` or `lifetime_budget_amount` |
| Ad set budget | `facebook_ads.adset_update` | `adset_id` and `daily_budget_amount` or `lifetime_budget_amount` |
| Pause or activate | `facebook_ads.campaign_update`, `adset_update`, `ad_update` | id, `status` |
| Delete | `campaign_delete`, `adset_delete`, `ad_delete` | id |

- Budgets are the user's number in the account currency. 30.000 COP is `30000`. Never multiply by 100. What Meta returns on reads is in minor units for currencies with cents.
- Change the budget type the object already has: one with `lifetime_budget` takes `lifetime_budget_amount`, and the amount is the new total for its whole life, not an addition. Say which one it is.
- One read after the change is enough to confirm it.
- With several ad sets, ask whether the amount is per ad set or in total.
- Prefer pausing to deleting: deleting cannot be undone and loses the history.
- Large budget jumps restart learning. Above about 20 % a day, mention it.

## More detail

- `references/find-existing.md`: find existing
- `references/edit-and-delete.md`: edit and delete
- `references/budgets.md`: budgets

## Checklist

- **Before:** Resolve the exact account and object IDs. Read the current settings and determine whether budget is controlled by the campaign or ad set. Clarify ambiguous names or percentage changes.
- **During:** Show current and proposed values, currency, timing and affected ads. Check parent status and available controls. For deletion explain the impact and ask explicitly. After approval recheck the original values and stop if they changed. Apply only the approved fields.
- **Answer:** Read back each object and list requested versus actual settings, failed edits and unchanged items. Do not retry an uncertain write without checking its result.
