---
name: microsoft-ads-campaign-management
description: Create and change Microsoft Advertising campaigns, ad groups, ads and keywords. Use when the user wants to launch, edit, pause or remove something in Microsoft Ads or Bing Ads.
---

# Microsoft Ads: campaign management

Covers campaigns, ad groups, responsive search ads and keywords.

1. Find the account with `list_accounts(connector="microsoft-ads")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. For a new campaign, show its total budget and that it starts paused; activating it needs its own yes. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `microsoft_ads.campaign_list` |
| Change | `microsoft_ads.campaign_create`, `microsoft_ads.campaign_update`, `microsoft_ads.adgroup_create`, `microsoft_ads.ad_create`, `microsoft_ads.keyword_create`, `microsoft_ads.keyword_update` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Create campaigns with status Paused. Turning them on is a separate decision for the user.
- Budgets and bids are plain amounts in the account currency.
- An answer may succeed as a whole and fail for one item: check the partial errors.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/campaign-creation-master-flow.md`: campaign creation master flow
- `references/campaign-types-and-bidding.md`: campaign types and bidding
- `references/budget-units.md`: budget units
- `references/connector-slug-and-headers.md`: connector slug and headers
- `references/schema-campaign-create.md`: schema campaign create
- `references/schema-adgroup-create.md`: schema adgroup create
- `references/schema-keyword-create.md`: schema keyword create
- `references/schema-ad-create.md`: schema ad create
- `references/error-recovery.md`: error recovery
- `references/connector-support-boundaries.md`: connector support boundaries
