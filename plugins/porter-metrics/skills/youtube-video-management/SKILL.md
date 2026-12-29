---
name: youtube-video-management
description: Upload and edit YouTube videos, set thumbnails, build playlists and answer or moderate comments. Use when the user wants to publish or change something on their YouTube channel.
---

# YouTube: video management

Covers videos, thumbnails, playlists and comments.

1. Find the account with `list_accounts(connector="youtube")` and read what exists before changing it.
2. Get the parameters with `list_actions(action="<action id>")`. Do not guess names or values.
3. Show what will change: the object, the value now and the new value. Go ahead once the user confirms that exact change; activating, raising a budget and deleting always need a yes after seeing it.
4. Run reads with `read_action` and changes with `execute_action`, one change at a time.
5. Read it back once and say what was done.

| Kind | Actions |
|---|---|
| Read | `youtube.comment_thread_list` |
| Change | `youtube.video_upload`, `youtube.video_update`, `youtube.thumbnail_set`, `youtube.playlist_create`, `youtube.playlist_item_add`, `youtube.comment_reply`, `youtube.video_delete` |

For anything else, describe the task to `list_actions(task="...")`. An empty result means Porter does not offer it: say so.

## Rules

- Uploads are private unless the user chooses another privacy.
- Ask whether the video is made for kids. It is the channel's legal statement: never fill it in.
- The file must be at a public download URL and weigh up to 200 MB.
- Deleting a video cannot be undone. Prefer making it private.
- After a failed change, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/manage-videos.md`: manage videos
- `references/comments.md`: comments
- `references/write-errors-and-limits.md`: write errors and limits
