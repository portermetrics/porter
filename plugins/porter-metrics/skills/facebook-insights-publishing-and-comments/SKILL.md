---
name: facebook-insights-publishing-and-comments
description: Publish, edit and delete Facebook Page posts, photos and videos, and answer or moderate comments. Use when the user wants to post to a Facebook Page or handle its comments.
---

# Facebook Insights: publishing and comments

Covers Page posts and comments.

1. Find the account with `list_accounts(connector="facebook-insights")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `facebook_insights.comment_list` |
| Change | `facebook_insights.post_create`, `facebook_insights.post_update`, `facebook_insights.post_delete`, `facebook_insights.photo_upload`, `facebook_insights.video_upload`, `facebook_insights.comment_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Show the Page, the text and the media, and publish only after the user approves that exact post.
- Photos and videos must be at a public URL; for a local file, `prepare_upload(purpose="public_url", path="<file name>")` returns one.
- Deleting a post also deletes its comments and its figures. It cannot be undone.
- After a failed change, check what exists before repeating it, so nothing is duplicated.
