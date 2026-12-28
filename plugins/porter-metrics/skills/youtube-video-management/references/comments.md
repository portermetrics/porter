# Comments

### Step 1 — find the comment (1 unit per page)

```
execute_action(action="youtube.comment_thread_list", account_id=..., params={
  "video_id": "<id>",
  "moderation_status": "published",   # or heldForReview / likelySpam: what waits for review
  "search_terms": "optional words",
  "max_results": 20                   # 1–100; follow nextPageToken with page_token
})
```
Each item is a thread: `snippet.topLevelComment.id` is the comment you reply to or moderate;
`replies.comments[]` are its answers (not always all of them).

### Reply

`execute_action(action="youtube.comment_reply", params={"parent_id": "<topLevelComment id>", "text": "..."})`.
The reply is public at once and signed by the channel: show the user the text before sending
when they did not dictate it word for word. Replies go to top-level comments only.

### Moderate

`execute_action(action="youtube.comment_set_moderation_status", params={"comment_id": "<id>", "moderation_status": "heldForReview"})`

| `moderation_status` | Effect | Undo |
|---|---|---|
| `heldForReview` | hidden until approved ("hide") | `published` |
| `rejected` | removed from view | `published` |
| `published` | approve / restore | — |

**The answer is not the result.** Google answers success even when nothing changed, and
comments written by the channel itself are not moderated at all (measured: every status
answered success and the comment stayed as it was). So the action answers
`confirmed: false`. Before telling the user it is done, read it back with
`youtube.comment_thread_list` on the same video: a held comment appears with
`moderation_status: "heldForReview"`, a rejected one is gone from the default (published)
list, an approved one is back in it. If the read shows no change, say so; do not retry.

Before `rejected` on several comments at once (`comment_id` with several ids separated
by commas), show the user which comments will be removed from view — author and text —
and confirm with the user; a batch reject on the wrong ids hides real customers' comments.

`ban_author: true` (only with `rejected`) also hides every future comment of that author on
the channel and is not undone by these actions — confirm with the user first. Only the
channel that owns the video can moderate its comments.

**No "mark as spam"**: Google deprecated `comments.markAsSpam`. To take spam down use
`rejected` (with `ban_author` if the user wants the author gone).
