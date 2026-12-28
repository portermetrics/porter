# One call build

### One structure, one preview, one yes, one write

Use this instead of the step-by-step writes of `references/manual-flow.md` whenever the brief
fits it: a NEW campaign with its ad sets, ads and (for leads) an instant form.

**Fast path — four calls, nothing else:** `list_accounts` → `campaign_preview` → (ONE yes) →
`campaign_create`. This skill and the preview's `params_schema` are all you need: do NOT open other
Meta skills or `list_actions` for schemas, and do not read pages, pixels, forms or cities yourself —
the preview applies every verified Meta rule and does those reads in the same call.

1. **Account.** `list_accounts(connector="facebook-ads")`; pass its `account_id` ref.
2. **Preview.** `execute_action(action="facebook_ads_build.campaign_preview", account_id=..., params={campaign,
   defaults, lead_form?, conversion?, media, ads, ad_sets})` — the shape is in its `params_schema`. Write
   amounts as the user's number in the account currency (never ×100); one ad set per audience segment;
   cities by name + country; interests by their ENGLISH name, as Meta names them (`"interests": ["Small
   business", "Retail", "Restaurants"]`) — exact names resolve; a close one may be picked with a warning
   (tell the user), else `needs_user` lists ids to pick. It writes nothing and does the reads itself
   (no `geolocation_search`, `interest_search`, `page_list`, `pixel_list` or `leadform_list` of your own).
3. **Read `status`.**
   - `ok` → show `summary_for_user` (plus any `warnings`) and ask ONE yes.
   - `needs_user` → ask exactly what `problems` lists (privacy policy URL, which Cali, a budget…), fix the
     structure, preview again.
   - `blocked` → each problem says what Meta would reject and the `fix`; apply it, or tell the user what
     cannot be built (`not-supported` in the facebook-ads-troubleshooting skill).
4. **Create, after the yes.** `execute_action(action="facebook_ads_build.campaign_create", ...)` with the
   SAME structure plus the `build_id` and `plan_hash` the preview returned. Never change the structure in
   between: a different plan answers `plan_changed` and writes nothing — show the new summary, ask again.
5. **Read the result.**
   - `created` → report `ids`. Campaign PAUSED, ad sets and ads ACTIVE (no delivery). `readback` is
     Meta's own read of the new campaign with its ad sets and ads: that IS the verification — no
     `object_read` / `*_list` afterwards.
   - `partial` → call `campaign_create` again with the same input once the user has approved it: finished steps replay
     with the same ids, nothing is duplicated. Resume within 24 h.
   - `failed` → tell the user which step Meta rejected (`meta_code` / `meta_subcode`,
     `error-codes` in the facebook-ads-troubleshooting skill) and what already exists. To fix: keep the `build_id`, change the
     failed part, preview, ask, create — unchanged steps replay.
   - `failed` with `applied_without_id` → it WAS created; find it by name with the matching `*_list` and
     do not retry it.
6. **Going live is its own yes**: readback shows them ACTIVE → ONE `campaign_update` (some ad sets
   only? pause the rest first).

### Media — the fewest calls

- **Image at a public https URL** → `media.<key>.url`. The create uploads it: no `image_upload` of yours.
- **A file on the user's computer:** `prepare_upload(purpose="public_url", path="<file name>")` hosts it and
  returns an `asset_url` to use as its URL.
- **Videos** → `video_upload` one at a time (Meta writes are serial per ad account: parallel ones hit
  rate limits), then `media.<key>.video_id` plus a thumbnail.

### When to stay on the manual path

Creating audiences or lookalikes, per-placement assets, Click-to-WhatsApp, editing an existing
campaign: do those with the single actions first (audience → id) and pass the ids into the
structure — or follow `references/manual-flow.md` when the build cannot express the brief.
