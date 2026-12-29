---
name: google-ads-campaign-management
description: Create and change Google Ads campaigns, ad groups, ads, keywords, negative keywords, budgets, bids and targeting. Use when the user wants to launch, edit, pause or remove something in Google Ads.
---

# Google Ads: campaign management

Covers campaigns, ad groups, ads, keywords, negative keywords, assets and budgets.

1. Find the account with `list_accounts(connector="google-ads")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `google_ads.campaign_list` |
| Change | `google_ads.campaign_create`, `google_ads.campaign_update`, `google_ads.adgroup_create`, `google_ads.adgroup_update`, `google_ads.ad_update`, `google_ads.budget_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Create campaigns with status PAUSED. Turning them on is a separate decision for the user.
- Writes take budgets and bids in micros: 50 in the account currency is `50000000`.
- A manager account cannot hold campaigns: use the client account.
- Removing a campaign, ad group or keyword cannot be undone. Prefer pausing.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/campaign-creation-master-flow.md`: campaign creation master flow
- `references/campaign-search.md`: campaign search
- `references/campaign-performance-max.md`: campaign performance max
- `references/campaign-demand-gen.md`: campaign demand gen
- `references/campaign-targeting.md`: campaign targeting
- `references/budget-and-micros.md`: budget and micros
- `references/schema-campaign-create.md`: schema campaign create
- `references/schema-adgroup-create.md`: schema adgroup create
- `references/creative-assets.md`: creative assets
- `references/mcc-vs-child-account.md`: mcc vs child account
- `references/connector-support-boundaries.md`: connector support boundaries
- `references/pmax-policy-limited.md`: pmax policy limited
- `references/account-troubleshooting.md`: account troubleshooting
