---
name: instagram-insights-publishing-and-comments
description: Publish photos, reels and carousels to Instagram and moderate comments. Use when the user wants to post to Instagram, or read, answer, hide or delete comments.
---

# Instagram Insights: publishing and comments

Covers posts and comments.

1. Find the account with `list_accounts(connector="instagram-insights")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `instagram_insights.comment_list` |
| Change | `instagram_insights.media_create`, `instagram_insights.media_status`, `instagram_insights.media_publish`, `instagram_insights.comment_hide`, `instagram_insights.comment_delete` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Show the image or video, the caption and the account, and publish only after the user approves that exact post.
- Media must be at a public URL; for a local file, `prepare_upload(purpose="public_url", path="<file name>")` returns one. Creating the media and publishing it are two steps; check the status in between for videos.
- Publishing is immediate: Porter does not schedule Instagram posts.
- A deleted comment cannot be recovered. Hiding it can be undone.
- After a failed change, check what exists before repeating it, so nothing is duplicated.
