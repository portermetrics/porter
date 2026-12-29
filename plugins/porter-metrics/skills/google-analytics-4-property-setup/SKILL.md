---
name: google-analytics-4-property-setup
description: Set up a Google Analytics 4 property - audiences, key events, custom dimensions and metrics, data streams and Google Ads links. Use when the user wants to change how GA4 is configured.
---

# Google Analytics 4: property setup

Covers audiences, key events, custom dimensions, custom metrics, data streams and Google Ads links.

1. Find the account with `list_accounts(connector="google-analytics-4")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `google_analytics_4.audience_list` |
| Change | `google_analytics_4.audience_create`, `google_analytics_4.conversion_update`, `google_analytics_4.customdimension_create`, `google_analytics_4.custommetric_create`, `google_analytics_4.googleadslink_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Configuration counts from the day it is made: it does not change past data. Tell the user.
- Deleting a property, a key event or a user's access affects everybody who uses it. Name what will be lost before asking for approval.
- After a failed change, check what exists before repeating it, so nothing is duplicated.
