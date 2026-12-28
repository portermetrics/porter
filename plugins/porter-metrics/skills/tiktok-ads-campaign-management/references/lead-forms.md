# Lead forms

### Instant forms and leads on TikTok

**Creating the form is NOT possible through the API.** TikTok instant forms are Instant
Pages built in Ads Manager's editor. If the user has none, say so and offer the website
lead capture path (LEAD_GENERATION objective with a pixel on their site) instead.

**Run an existing form**
1. `tiktok_ads.page_list` (business_type `LEAD_GEN`) → the form's `page_id`.
2. Campaign `objective_type: LEAD_GENERATION`; ad group `promotion_type: LEAD_GENERATION`,
   `promotion_target_type: INSTANT_PAGE`, `optimization_goal: LEAD_GENERATION`, `billing_event: OCPM`; ad with the creative and
   the instant page bound to it (see `references/schema-ad-create.md`).

**Download the leads** (asynchronous export)
1. `tiktok_ads.lead_task_create` with exactly one of `page_id` or `ad_id` (the form, or
   one lead-gen ad) → `data.task_id`.
2. `tiktok_ads.lead_task_check` with that `task_id` AND the same `page_id` or `ad_id`
   the task was created with; repeat until `data.status` is `SUCCEED` (`CREATED` /
   `RUNNING` mean wait, `FAILED` means create a new task).
3. `tiktok_ads.lead_task_download` with `task_id` → the rows (name, email, phone and the
   form's custom fields).

Leads are personal data: hand them to the user's CRM or a Porter export, do not paste
them into the chat beyond a small sample. A 403 means **Lead Management** is missing on
the connection or on Porter's app — see `references/error-recovery.md`.
