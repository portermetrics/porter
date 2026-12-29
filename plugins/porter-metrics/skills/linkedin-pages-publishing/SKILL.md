---
name: linkedin-pages-publishing
description: Publish, edit and delete posts on a LinkedIn company Page and comment as the Page. Use when the user wants to post to their LinkedIn Page.
---

# LinkedIn Pages: publishing

Covers Page posts and comments.

1. Find the account with `list_accounts(connector="linkedin-pages")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Change | `linkedin_pages.post_create`, `linkedin_pages.post_update`, `linkedin_pages.post_delete`, `linkedin_pages.image_upload`, `linkedin_pages.video_upload`, `linkedin_pages.comment_create` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Show the Page, the text and the media, and publish only after the user approves that exact post.
- Deleting a post cannot be undone.
- After a failed change, check what exists before repeating it, so nothing is duplicated.
