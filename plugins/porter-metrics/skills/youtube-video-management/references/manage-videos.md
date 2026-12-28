# Manage videos

### Step 0 — the channel

`list_accounts(connector="youtube")` — one account per connected channel. Pass its
`account_id` to every `execute_action` below. A video id is the 11 characters after
`v=` (or after `youtu.be/`) in its URL; ids of the channel's videos are also in
`query_data` on the `youtube` connector.

### Upload → thumbnail → playlist (the usual order)

1. **Upload** (uses part of the daily limit — see `references/write-errors-and-limits.md`):
```
execute_action(action="youtube.video_upload", account_id=..., params={
  "video_url": "<public direct-download URL>",   # Drive/Dropbox *share pages* do not work
  "title": "≤100 chars, no < or >",
  "description": "optional",
  "tags": ["optional", "list"],
  "privacy_status": "private",                   # default; unlisted/public only if the user asks
  "self_declared_made_for_kids": false           # REQUIRED: ask the user, never assume (COPPA)
})
```
   - `self_declared_made_for_kids` is the channel's legal declaration. Ask the user; do not
     fill it in.
   - Subscribers are not notified unless `notify_subscribers: true` (only when the user asks).
   - Cap 200 MiB. A bigger file: the user uploads it in YouTube Studio.
   - The answer is the new video resource: keep its `id`. YouTube processes the file for a
     few minutes after that; `status.uploadStatus` goes from `uploaded` to `processed`.
   - Report the privacy from the answer's `status.privacyStatus`, not from what you asked
     for. Google documents that API projects not yet through YouTube's audit may get uploads
     locked to private; if the user asked for public and the answer or a later read says
     private, tell them so — they can publish it in YouTube Studio.
2. **Thumbnail**: `execute_action(action="youtube.thumbnail_set", params={"video_id": "<id>", "image_url": "<public JPEG/PNG ≤2 MB>"})`.
   Custom thumbnails need a verified channel; if YouTube refuses, say so.
3. **Playlist**:
   - existing one: `youtube.playlist_list` (1 unit) → pick the `id` by `snippet.title`;
   - new one: `youtube.playlist_create` with `title` (private by default) → its `id`;
   - then `youtube.playlist_item_add` with `playlist_id` and `video_id` (`position` 0 = first,
     omit to append).

### Edit a video

`youtube.video_update` with `video_id` and ONLY what changes: `title`,
`description`, `tags` (replaces the list), `category_id`, `privacy_status`. Porter reads the
video first and keeps every field you do not pass. `"description": ""` or `"tags": []` clear
them. Setting `public`/`unlisted` cancels a scheduled publish time.

Confirm with the user before switching a video to `public`: it is visible to everyone at once.

### Delete — irreversible

`youtube.video_delete` removes the video, its views, comments and URL for good.
Confirm with the user, naming the video's title, before calling it. To hide a video without
losing it, use `youtube.video_update` with `privacy_status: "private"` instead.

### Read back

Report a change as done only after the action answered success, and report what the answer
says (title, privacy), not what you sent. For a visible check, the
video's own page in YouTube Studio; metrics of the channel and its videos are `query_data`
on the `youtube` connector (stored data, not real time).
