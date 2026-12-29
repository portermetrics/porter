---
name: linkedin-ads-campaign-management
description: Create and change LinkedIn campaign groups, campaigns and creatives, with their budgets, schedule and targeting. Use when the user wants to launch, edit or pause something in LinkedIn Ads.
---

# LinkedIn Ads: campaign management

Covers campaign groups, campaigns and creatives.

1. Find the account with `list_accounts(connector="linkedin-ads")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. For a new campaign, show its total budget and that it starts as a draft; activating it needs its own yes. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `linkedin_ads.campaigngroup_list`, `linkedin_ads.campaign_list` |
| Change | `linkedin_ads.campaigngroup_create`, `linkedin_ads.campaign_create`, `linkedin_ads.campaign_update`, `linkedin_ads.creative_create`, `linkedin_ads.creative_update` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Create campaigns as DRAFT or PAUSED. Turning them on is a separate decision for the user.
- Send only the fields that change.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/campaign-creation-master-flow.md`: campaign creation master flow
- `references/money-urns-and-ids.md`: money urns and ids
- `references/schema-campaigngroup-create.md`: schema campaigngroup create
- `references/schema-campaign-create.md`: schema campaign create
- `references/schema-creative-create.md`: schema creative create
- `references/targeting-facets.md`: targeting facets
- `references/partial-update-rule.md`: partial update rule
- `references/write-403-account-enrollment.md`: write 403 account enrollment
