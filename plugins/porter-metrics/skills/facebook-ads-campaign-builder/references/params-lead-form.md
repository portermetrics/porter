# Params lead form

### `facebook_ads.leadform_create`

| Param | Req. | Notes |
|---|---|---|
| `page_id` | yes | The Page that owns the form. Porter resolves the Page token from it — never pass `access_token`. |
| `name` | yes | Unique per Page (see collisions). |
| `questions` | yes | Rules below. |
| `privacy_policy_url` | yes | Flat param, answers 200. Not a nested `privacy_policy` object. |
| `follow_up_action_url` | send it | The schema marks it optional, but Meta has refused forms without it (1892085). Use the brand's site. |
| `thank_you_title` / `thank_you_body` / `thank_you_button_type` / `thank_you_website_url` / `thank_you_button_text` | no | Porter fills defaults; button type default `VIEW_WEBSITE`. |
| `is_optimized_for_quality` | no | `true` = higher-intent form with a review step. |

No other params are accepted (no `locale`, no `privacy_policy_link_text`): Porter rejects
undeclared params on this action. So Porter cannot set the form's language: write the texts you
control (`name`, `thank_you_title`, `thank_you_body`, CUSTOM questions) in the user's language,
and say in the plan that the labels Meta generates for standard questions (name, email, phone)
follow the form's default language and can be changed in Ads Manager.

### Question rules (the usual cause of failures)

1. **Standard types take ONLY `{"type": "..."}`** — `FULL_NAME`, `FIRST_NAME`, `LAST_NAME`,
   `EMAIL`, `PHONE`, `CITY`, `STATE`, `COUNTRY`, `ZIP`, `POST_CODE`, `DOB`, `GENDER`,
   `JOB_TITLE`, `COMPANY_NAME`, `WORK_EMAIL`, `WORK_PHONE_NUMBER`, `WEBSITE`. A `label` →
   1892063; a `key` → code 1 "unknown error" that is NOT transient.
2. **`PHONE`, not `PHONE_NUMBER`** (code 100).
3. **Multiple-choice `CUSTOM`**: `{"type": "CUSTOM", "key": "business_type", "label": "Tipo de
   negocio", "options": [{"value": "Restaurante", "key": "restaurante"}]}` — each option needs
   `value` AND `key` (1892091).
4. **Free-text `CUSTOM`**: `{type, key, label}` only — no `options`, no `input_type` (code 100).

### Reuse and name collisions

`facebook_ads.leadform_list` `{page_id}` first and reuse a form with the same name. A reused form
keeps its questions — to change them, create one with a new name. Forms outlive campaigns, and
drafts do not show in the list, so `1892019` "Form name already exists" can appear even when the
list had no match: a suffixed name (e.g. `… - 2026-10-07`) works, but ask first — forms can only
be archived, never deleted, so the Page keeps both.

### Frozen after create

Questions, privacy URL, follow-up URL, thank-you fields, `is_optimized_for_quality`.
`facebook_ads.leadform_update` only changes `name`, `status` (`ACTIVE` / `ARCHIVED`, one-way),
`tracking_parameters`, `block_for_native_devices`. `leadform_update` also takes `page_id` — the Page
that owns the form, the same one passed to `leadform_list`; Porter resolves that Page's token from it,
and it is not an editable field.

### Page token errors

A 502 mentioning `pages_read_engagement` means the connected user lacks that permission on the
Page — passing a token yourself does not help. See the "page access token" guide (`get_knowledge`).
