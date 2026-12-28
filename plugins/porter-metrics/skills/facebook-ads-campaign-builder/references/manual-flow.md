# Manual flow

**NEW or `existing_id` campaign and `facebook_ads_build.campaign_preview` in your catalog? Use `references/one-call-build.md`:**
it does the reads and image uploads. This flow: what it cannot express, and edits.

### Execution policy

1. **Every image and video is ready before the plan.** Porter does not create them here: ask the user
   for a public URL or a file. A video ad also needs a thumbnail image.
2. **Discover in one parallel pass, only what the brief needs** (step 0,
   `references/manual-setup-and-ad-sets.md`). Never read another ad account. Never convert budgets:
   the connector does.
3. **ONE plan, ONE confirmation.** Campaign, every ad set (audience, geo, budget in the account
   currency), every ad with its image or video and copy, the lead form, the Page — all `PAUSED`.
4. **After the yes, execute without re-asking, serially.** Every Meta write waits for the yes,
   uploads included. One write at a time per ad account (parallel writes hit rate limits).
   Fix technical errors yourself; re-ask ONLY if the fix changes objective,
   budget or structure.
5. **ONE verification read at the end** (step 7 of `references/manual-ads-and-launch.md`).
6. **Going live is its own yes.** Creates send `status: PAUSED`, never `ACTIVE` (build: the top new
   object); activating is a later `*_update` after a yes to spend. Changing or deleting what the
   client had needs its own yes too.
7. **Never promise to come back** — nothing resumes your turn. Retry now
   (`error-codes` in the facebook-ads-troubleshooting skill) or report what exists (ids, `PAUSED`) and what is left.

### Fast path — params are here; no `list_actions` / `get_knowledge` for them

| Actions | Params in |
|---|---|
| `page_list`, `pixel_list`, `geolocation_search`, `interest_search`, `leadform_list`, `customaudience_list`, `object_read` | `references/manual-setup-and-ad-sets.md` |
| `campaign_create`, `adset_create`, `leadform_create`, `ad_create` | `references/params-campaign.md`, `references/params-ad-set.md`, `references/params-lead-form.md`, `references/params-ad.md` |
| `image_upload`, `video_upload` | `references/manual-ads-and-launch.md` |

`list_actions` only if a params rejection does not name the fix.

### Never

- **Lead form on the AD only:** `lead_gen_form_id` on `ad_create`, NEVER
  `promoted_object_lead_gen_form_id` on the ad set.
- **Special ad category** (credit, loans, insurance → `FINANCIAL_PRODUCTS_SERVICES`; housing;
  jobs; politics): declare it + `special_ad_category_country`; ad sets 18-65+, no genders;
  gambling: escalate. Never `["NONE"]` → the `facebook-ads-special-categories` skill.
- **Budgets:** the user's number on `*_amount`, never ×100 → `budgets` in the facebook-ads-campaign-editing skill.
- **Ad copy:** every `ad_create` has `message` + `headline` (not `body` / `title`).
- Objective × `optimization_goal` × `destination_type`: a row of `references/objective-matrix.md`.
- Not buildable → `not-supported` in the facebook-ads-troubleshooting skill; say so in the plan.

### Structure and call rules

- One ad set + one ad per audience segment ("Prospección + Retargeting + Lookalike" = 3 + 3);
  counts must match the plan.
- `account_id` = the ref from `list_accounts`; never put `act_…` (except as an id to read),
  `source_user_id` or `company_id` in `params`. Undeclared params are REJECTED with the accepted
  names: fix the name, never invent one.

### Routing

| Need | Where |
|---|---|
| Steps 0-3: discovery, lead form, campaign, ad sets | `references/manual-setup-and-ad-sets.md` |
| Steps 4-7: creative, ad, activation, verification | `references/manual-ads-and-launch.md` |
| Objective recipes | `references/leads.md`, `references/traffic.md`, `references/sales.md` |
| A write failed | `error-codes` in the facebook-ads-troubleshooting skill |
