# Custom audiences

### Custom audiences (customer file) on TikTok

TikTok builds customer-file audiences in two steps — unlike Meta's single add_users:

**1. Upload the identifiers** — `tiktok_ads.audience_file_upload`
Pass ONE of: `emails` (raw addresses; Porter lowercases, trims and SHA-256 hashes),
`phones` (raw E.164 with country code; Porter hashes), `hashes` (already SHA-256 hex, with
`calculate_type` e.g. `EMAIL_SHA256`), or `file_base64` (a ready file, one hash per line,
with `calculate_type`). Response: `data.file_path`. Porter adds the MD5 `file_signature`.

**2. Create the audience** — `tiktok_ads.audience_create` with `custom_audience_name`,
`calculate_type` (the type from step 1) and `file_paths: [<file_path>]`. Response:
`data.custom_audience_id`. TikTok matches the file asynchronously: `tiktok_ads.audience_get`
shows the processing status and size; a fresh audience is not usable in an ad group
until it finishes (minutes to hours), and small lists may match too few people to run.

**Add / remove people** — `tiktok_ads.audience_update` with `custom_audience_id`,
`action: APPEND | REMOVE` and `file_paths` from a new `audience_file_upload`.

**Lookalike** — `tiktok_ads.audience_lookalike_create` with `custom_audience_name`,
`source_audience_id`, `location_ids` (region ids from `tiktok_ads.region_list`),
`audience_size: NARROW | BALANCED | BROAD`, optional `placements` (`TikTok`, `Pangle`,
`TopBuzz & BuzzVideo`; default TikTok) and `mobile_os: ALL | ANDROID | IOS` (default ALL).
TikTok requires the source audience to have **at least 1,000 matched people**
(reason `AUDIENCE_TOO_SMALL` otherwise) and to have finished processing.
Response: `data.custom_audience_id`.

**Use it** — `tiktok_ads.adgroup_create` / `adgroup_update` take `audience_ids` (include)
and `excluded_audience_ids`. `tiktok_ads.audience_list` enumerates what exists;
`tiktok_ads.audience_delete` removes audiences not in use by an active ad group.

A 403 on any of these means the connection or Porter's app lacks **Audience
Management** — see `references/error-recovery.md`. Today that permission is pending approval of
Porter's TikTok app, so do not ask the user to reconnect: say custom audiences are not
available yet, offer interest or region targeting, and offer to report it once with `report_bug`. Show the user the text and send it only if they agree.
