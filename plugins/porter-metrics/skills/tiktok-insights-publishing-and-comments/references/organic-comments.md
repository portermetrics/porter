# Organic comments

### Find the video first

Comments hang off a `video_id` = the `item_id` from
`execute_action(action="tiktok_insights.video_list", params={"fields": "[\"item_id\",\"caption\",\"create_time\",\"comments\"]", "max_count": 20})`
("my last video" = the newest `create_time`). `business_id` is auto-filled; never pass it.

### Read

```
execute_action(action="tiktok_insights.comment_list", params={
  "video_id": "<item_id>",
  "include_replies": true,        # up to 3 replies inline per comment
  "status": "ALL",                # ALL (default) includes HIDDEN ones; PUBLIC only visible ones
  "sort_field": "likes",          # likes | replies | create_time — omit for TikTok's smart order
  "sort_order": "desc",           # asc | desc | smart
  "max_count": 30                 # 1–30 per page; page with the returned cursor while has_more
})
```
Each `comments[]` entry: `comment_id`, `text` (or `image_url`), `likes`, `replies`, `owner`
(the account wrote it), `liked` (the account liked it), `pinned`, `status` (`PUBLIC` |
`HIDDEN`), `username`, `display_name`, `create_time`, `parent_comment_id` (replies only),
`unique_identifier` (stable commenter id — `user_id` is deprecated). TikTok may return
fewer than `max_count` even with `has_more: true` (trust & safety filtering).

All replies to one comment: `tiktok_insights.comment_reply_list` (`video_id`, `comment_id`,
same `status`/`sort_*`/`cursor`/`max_count`).

### Write — every one of these is visible to the audience the moment it lands

- **Reply**: `execute_action(action="tiktok_insights.comment_reply", params={"video_id": …, "comment_id": …, "text": "≤1,200 chars"})`
  → `data.comment_id` (the reply), `parent_comment_id`.
- **New top-level comment** on the account's own video:
  `execute_action(action="tiktok_insights.comment_create", params={"video_id": …, "text": "…"})`.
- **Image instead of text** (reply or top-level): first
  `tiktok_insights.comment_image_upload` (`image_url` Porter-hosted, or `image_base64`; JPG/PNG/WebP
  ≤5 MB, ≥360×360) → `data.image_uri`, `width`, `height`; then pass `image_uri` +
  `image_width` + `image_height` instead of `text`.
- **Like / unlike** as the account: `tiktok_insights.comment_like` (`comment_id`, `action`: `LIKE` | `UNLIKE`).
- **Hide / unhide**: `tiktok_insights.comment_hide` (`comment_id`, `video_id`, `action`: `HIDE` | `UNHIDE`).
  `UNHIDE` can answer a generic 40002 ("Something is wrong", seen on the account's own comment) or
  not apply when moderation keeps the comment hidden — confirm with `comment_list` (`status`).
  Hiding is the ONLY way to take another person's comment out of public view; it is reversible.
- **Delete**: `tiktok_insights.comment_delete` (`comment_id`) — works only on comments the account
  itself wrote. Deleting a customer's comment is impossible; hide it instead and say so.

### Moderation recipe ("hide the negative/offensive comments")

1. `video_list` → the videos in scope (or the one the user named).
2. `comment_list` per video with `status: "PUBLIC"` and `include_replies: true`.
3. Read `text` yourself and pick the offensive/spam ones — TikTok does not classify them.
4. Show the user the list (`username`, `text`) and confirm before hiding, unless they already
   said "hide them all".
5. `comment_hide` with `action: "HIDE"` per comment; answer legitimate questions with
   `comment_reply`.
6. Mention that hidden comments stay visible to their authors and can be restored with `UNHIDE`.

Rate limit: 40 calls per minute per account per endpoint — moderate in batches, do not fire
hundreds of `comment_hide` calls at once.
