# Connector support boundaries

### TikTok Ads connector — support boundaries

**Supported write actions** (run via `execute_action`, action ref `tiktok_ads.<verb>`):
- `tiktok_ads.campaign_create` / `tiktok_ads.campaign_update` / `tiktok_ads.campaign_status_update`
- `tiktok_ads.adgroup_create` / `tiktok_ads.adgroup_update` / `tiktok_ads.adgroup_status_update`
- `tiktok_ads.ad_create` / `tiktok_ads.ad_update` / `tiktok_ads.ad_status_update`
- `tiktok_ads.image_upload`, `tiktok_ads.video_upload` (public URL via `image_url`/`video_url`, or a local
  file through `prepare_upload` — see `references/asset-upload-and-cover.md`), `tiktok_ads.video_suggest_cover`
- `tiktok_ads.audience_file_upload` → `tiktok_ads.audience_create` / `tiktok_ads.audience_update`,
  `tiktok_ads.audience_lookalike_create`, `tiktok_ads.audience_delete` (see `references/custom-audiences.md`)
- `tiktok_ads.comment_status_update` (hide/show), `tiktok_ads.comment_reply` (see `references/ad-comments.md`)
- `tiktok_ads.lead_task_create` → `tiktok_ads.lead_task_check` → `tiktok_ads.lead_task_download` (see `references/lead-forms.md`)
- Multi-creative: `tiktok_ads.ad_create` with a `creatives` array (1-20 creative objects) instead of flat params

**Read / discovery actions**: `tiktok_ads.campaign_list` / `tiktok_ads.campaign_get`,
`tiktok_ads.adgroup_list` / `tiktok_ads.adgroup_get`, `tiktok_ads.ad_list` / `tiktok_ads.ad_get`,
`tiktok_ads.advertiser_info` (currency + timezone), `tiktok_ads.identity_list`,
`tiktok_ads.region_list`, `tiktok_ads.interest_category_list`,
`tiktok_ads.interest_keyword_recommend`, `tiktok_ads.audience_list` / `tiktok_ads.audience_get`,
`tiktok_ads.pixel_list` (Events Manager code → numeric pixel_id), `tiktok_ads.video_info`,
`tiktok_ads.comment_list`, `tiktok_ads.page_list` (instant pages / forms), `tiktok_ads.report_get`.

**NOT supported — escalate, don't fake a call**:
- **Creating an instant form** — TikTok's API cannot build an Instant Page; the form is
  made in Ads Manager's Instant Page editor. Once it exists, `tiktok_ads.page_list` finds
  it and `promotion_type: LEAD_GENERATION` runs it (see `references/lead-forms.md`).
- **Identity creation** — there is no action to create/authorize an identity; one
  must already exist on the ad account (see `references/identity-requirement.md`).
- **Dynamic Creative / Smart Creative optimisation flags** — `creatives[]` gives several
  creatives in one ad; TikTok's automatic creative mixing is not exposed.
- **Catalog / product-sales (Shop) ads** — no catalog actions yet.
- **GMV Max campaigns** — no action excludes a creative or removes a product from a
  GMV Max campaign. Reading GMV Max IS supported through `query_data` (see
  `gmv-max-reporting` in the tiktok-ads-reporting skill).

When the user asks for one of the unsupported items, say so plainly and offer the
closest supported path (e.g. website lead capture instead of an instant form).

**Pending app approval**: custom audiences (`tiktok_ads.audience_*`) and identity discovery
(`tiktok_ads.identity_list`) answer 403 until TikTok approves Porter's app
for Audience Management and Creative Management. Reconnecting does not change that — see
`references/error-recovery.md`.
