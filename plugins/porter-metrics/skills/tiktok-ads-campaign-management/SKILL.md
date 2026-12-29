---
name: tiktok-ads-campaign-management
description: Create and change TikTok campaigns, ad groups, ads, audiences and lead forms, and answer ad comments. Use when the user wants to launch, edit, pause or scale something in TikTok Ads.
---

# TikTok Ads: campaign management

Covers campaigns, ad groups, ads, audiences and lead forms.

1. Find the account with `list_accounts(connector="tiktok-ads")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. For a new campaign, show its total budget and that it starts paused; activating it needs its own yes. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `tiktok_ads.identity_list` |
| Change | `tiktok_ads.campaign_create`, `tiktok_ads.campaign_update`, `tiktok_ads.campaign_status_update`, `tiktok_ads.adgroup_create`, `tiktok_ads.adgroup_update`, `tiktok_ads.ad_create`, `tiktok_ads.video_upload`, `tiktok_ads.audience_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Create everything disabled. Turning it on is a separate decision for the user.
- Budgets are whole units of the account currency: 50 is 50, not 5000.
- Every ad needs an identity: list them and let the user choose the TikTok account that signs it.
- Videos and images must be at a public URL.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/campaign-creation-master-flow.md`: campaign creation master flow
- `references/objective-optimization-billing.md`: objective optimization billing
- `references/schema-campaign-create.md`: schema campaign create
- `references/schema-adgroup-create.md`: schema adgroup create
- `references/schema-ad-create.md`: schema ad create
- `references/identity-requirement.md`: identity requirement
- `references/budget-units.md`: budget units
- `references/asset-upload-and-cover.md`: asset upload and cover
- `references/custom-audiences.md`: custom audiences
- `references/ad-comments.md`: ad comments
- `references/lead-forms.md`: lead forms
- `references/error-recovery.md`: error recovery
- `references/connector-support-boundaries.md`: connector support boundaries
