# Manual ads and launch

**4. Creative upload** — `facebook_ads.image_upload` / `facebook_ads.video_upload`

- Uploads are Meta writes: only AFTER the plan's yes (before it, the proxy rejects them).
- Public https URL → `params={url}`; a Porter creative's `asset_url` is one. Porter fetches it
  server-side (no byte cap). Returns `{images: {<name>: {hash}}}` / `{video_id}`.
- **A file on the user's computer:** `prepare_upload(purpose="public_url", path="<file name>")` hosts it and
  returns an `asset_url` to use as its URL.

- Upload every asset the plan needs, then create the ads.

**5. Ad** — `facebook_ads.ad_create`

```
params={name, adset_id, page_id, message, headline, description?, link,
        image_hash | picture | video_id, cta_type, url_tags?, lead_gen_form_id?}
```

- Names: `headline` (not `title`), `message` (not `body`), `link` (not `url`), `cta_type`
  (not `call_to_action`) — 15 legal values in `references/buttons.md`. UTMs go in `url_tags`
  as a bare query string (`utm_source=facebook&utm_medium=paid`).
- Exactly one of `image_hash` / `picture` / `video_id` for a single-creative ad. Several images
  or videos in one ad, carousel, per-placement assets → `references/several-images-or-videos.md`.
- Video ad: a thumbnail `image_hash` is REQUIRED (1443226) and `description` is refused (1443050).
- LEADS: `lead_gen_form_id` goes here, and `link` is STILL required (2061015) and must be an
  external URL — a facebook.com link trips 1815316.
- Other params: `references/params-ad.md`.

**6. Activation — only after its own explicit yes**

When you KNOW the ad sets and ads are ACTIVE — the `readback` of this build shows them — going live
is ONE `facebook_ads.campaign_update` with `{campaign_id, status: "ACTIVE"}`. Only some ad sets live?
First `adset_update` the others to `PAUSED`, then the campaign. Otherwise (built by hand, an older
build, a campaign from another session) read it once with `object_read` (`adsets{status},ads{status}`)
and flip what is `PAUSED` in REVERSE order — ad → ad set → campaign — with `facebook_ads.ad_update` /
`adset_update` / `campaign_update` and `{<entity>_id, status: "ACTIVE"}`. The approval of the build
plan is not approval to spend.

**7. One verification read, after the last write**

This is the one read the flow allows, budgets included: it reports what now exists.

```
execute_action(action="facebook_ads.object_read", account_id=<ref>, params={object_id: "<campaign_id>",
  fields: "name,status,effective_status,adsets{id,name,status,daily_budget,optimization_goal},ads{id,name,status,effective_status}"})
```

- If that nested read errors or comes back without `adsets` / `ads`, fall back to one
  `facebook_ads.object_read` per id you captured while creating (`fields: "name,status"`).
- Compare against the plan: the count of ad sets and ads must match. Create only what is
  missing, then report.
- Budgets come back in Meta minor units (USD 3000 = $30; COP 50000 = 50,000). Report the
  user's amount.
- Do not verify with a `*_list` action (it can return `{data:[]}` for objects that exist) and do
  not read after every write. Read an ad's creative only if something looks wrong — nest it under
  `creative{...}` (see `find-existing` in the facebook-ads-campaign-editing skill).
