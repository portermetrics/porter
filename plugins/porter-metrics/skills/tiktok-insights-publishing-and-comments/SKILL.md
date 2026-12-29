---
name: tiktok-insights-publishing-and-comments
description: Publish videos and photos to TikTok and read, answer, hide or delete comments. Use when the user wants to post to their TikTok account, handle comments or authorize a post as a Spark Ad.
---

# TikTok Insights: publishing and comments

Covers videos, photos and comments.

1. Find the account with `list_accounts(connector="tiktok-insights")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `tiktok_insights.publish_settings_get`, `tiktok_insights.publish_status_get`, `tiktok_insights.comment_list` |
| Change | `tiktok_insights.video_publish`, `tiktok_insights.photo_publish`, `tiktok_insights.comment_reply`, `tiktok_insights.comment_hide` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Read the publish settings first: TikTok requires the user to choose who can see the post, and whether it is branded content.
- Show the video, the text and the privacy, and publish only after the user approves that exact post.
- The video must be at a public URL. Publishing takes a moment: check its status before saying it is live.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/organic-publish-video.md`: organic publish video
- `references/organic-publish-photos.md`: organic publish photos
- `references/organic-comments.md`: organic comments
- `references/organic-spark-ads.md`: organic spark ads
- `references/organic-error-recovery.md`: organic error recovery
- `references/organic-support-boundaries.md`: organic support boundaries
