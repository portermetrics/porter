# Write errors and limits

### When the daily limit is reached — what to tell the user

On `quota_exhausted` or `quota_company_exhausted`: tell the user that Porter's YouTube upload
limit for today was reached, that uploads resume tomorrow, and offer to schedule the rest for
tomorrow. The limit is on Porter's side, so there is nothing for the user to set up in Google Cloud.

Never retry a write that answered an error without changing something, and do not upload "to test": every
upload uses part of the day's limit.

### Errors

| What the action answers | Meaning | Do |
|---|---|---|
| `missing_scope` (403) | the YouTube connection can read but was not given permission to manage the channel | give the user the `reauth_url` from the error: it asks Google for that permission. Not the link from `connect_account(connector="youtube")`, which asks for read permissions only and would leave the error as it is. The page lists the YouTube connection as already connected: the user must click **Reauthorize** next to it — opening the link alone changes nothing — and accept the new permission on Google's screen; reading keeps working meanwhile. Then run the action again |
| `quota_exhausted` / `quota_company_exhausted` (429, `retry_after_seconds`) | Porter's daily YouTube limit is used up | say it as above (limit reached for today, resumes tomorrow, offer to schedule the rest); retrying before the reset fails the same way. Do not loop |
| `rate_limited` (429) | too many calls too fast | wait a minute, then once more |
| 404 / "not found" on a video or comment | wrong id, deleted, or it belongs to another channel | check the id with the user; nothing was changed |
| `forbidden` (403) on a video or comment | the connected channel does not own it | only the owner channel can change it |
| Google warns on the consent screen that the app is not verified | Google has not verified Porter's app for this permission yet | explain that, and only for a link you just got from Porter (`connect_account(connector="youtube")` or a `reauth_url`). Never tell the user to ignore a security warning or walk them past it: whether to continue is their call, and if they would rather wait, writing to YouTube waits too |

If `missing_scope` comes back after the user says they reconnected, the reconnection did not
finish with the write permission (Reauthorize was not clicked, Google's screen was not reached,
or the permission was left unchecked): follow the error's `hint` and ask them to repeat those
steps. Only when the error's `hint` says the stored connection already has the permission is it
a fault: then offer to report it with `report_bug` and do not ask the user to reconnect again. Show the user the text and send it only if they agree.

### Not possible through Porter (say so, do not improvise)

- Schedule a publish time, edit captions/subtitles, end screens, cards, chapters, community
  posts, Shorts-specific settings, monetization, live streams.
- Replace the file of an existing video (upload a new one instead).
- Change the "made for kids" declaration after upload (YouTube Studio).
- Act on a channel the user has not connected, or on someone else's videos and comments.
- Delete a playlist, remove a playlist item or delete a reply: not exposed — YouTube Studio.
