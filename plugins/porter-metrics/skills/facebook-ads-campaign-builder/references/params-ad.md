# Params ad

### `facebook_ads.ad_create`

Required: `name`, `adset_id` (immutable), `page_id` (optional only with `object_story_id`, below).

| Param | Type | Notes |
|---|---|---|
| `message` | string | Primary text (≈125 chars). Not `body` / `text`. |
| `headline` | string | Bold line under the media (≈40 chars). Not `title`. |
| `description` | string | Small line (≈30 chars). Refused on video ads (1443050). |
| `link` | URL | Destination. Required for every objective, lead ads included (2061015); external only — facebook.com trips 1815316. |
| `url_tags` | string | UTMs as a bare query string, no `?`. |
| `image_hash` / `picture` / `video_id` | string | Exactly one for a single-creative ad. `image_hash` from `facebook_ads.image_upload`; `video_id` from `facebook_ads.video_upload`. |
| `cta_type` | enum | 15 values, WhatsApp `WHATSAPP_MESSAGE` and Messenger `MESSAGE_PAGE` included — `references/buttons.md`. Not `call_to_action` / `call_to_action_type`. |
| `cta_link` | URL | Where the button goes, if different from `link`. |
| `lead_gen_form_id` | string | Lead ads: the ONLY place the form binds. |
| `child_attachments` | object[] | Carousel, 2-10 cards `{link, name, description, image_hash, call_to_action: {type, value: {link}}}`; top-level `message` / `link` stay as parent text and fallback. With `product_set_id` they are COVER cards instead: one is enough, sent with `static_card: true` before the products. |
| `product_set_id` | string | Catalog ad: Meta shows one card per product of the set (the ad set's set). `headline` / `description` / `message` take placeholders (`{{product.name}}`, `{{product.price}}`). The cover goes in `child_attachments`; top-level `image_hash` / `picture` / `video_id` and `cards` are rejected with it — `references/catalog.md`. |
| `multi_share_optimized` / `multi_share_end_card` | boolean | Carousel options, default true. |
| `instagram_actor_id` | string | Instagram account for IG placements (placement customisation needs a real one — 1772103). |
| `image_hashes`, `video_ids`, `dca_*`, `asset_customization_rules` | arrays | Several assets in one ad — `references/several-images-or-videos.md`. |
| `status` | string | send `PAUSED`; never create `ACTIVE`. |

**Video ads** (`video_id` set): Porter writes `headline` into `video_data.title` and moves `link`
into the CTA. A thumbnail is REQUIRED — pass an uploaded `image_hash` (1443226); Meta does not
pick a frame. Omit `description` (1443050).

To swap the creative's structure (link → video, carousel layout) delete and recreate the ad —
`edit-and-delete` in the facebook-ads-campaign-editing skill.

### Promote (boost) an existing post

When the user wants an EXISTING post as the ad (keeping its likes, comments and shares), send the
post's id instead of building a creative. The ad uses the post's own text and media, so `message`,
`link`, `headline`, `image_hash`, `video_id`, carousel and `dca_*` params are rejected with it.

- **Facebook Page post** → `object_story_id: "{page_id}_{post_id}"`, from
  `facebook_ads.page_post_list` `{page_id}`. `page_id` is optional (if sent, the post's Page);
  `instagram_user_id` also runs it on Instagram placements. No `cta_*`: the post keeps its button.
- **Instagram post, Reels included** → `source_instagram_media_id` (the media id) + `page_id`
  (the Facebook Page linked to that Instagram account) + `instagram_user_id` (that Page's
  `instagram_business_account` id: `facebook_ads.page_list` with
  `fields=id,name,instagram_business_account`). Find the media with
  `facebook_ads.instagram_post_list` `{page_id, instagram_user_id}` (Reels have
  `media_product_type=REELS`). Optional button: `cta_type` + `cta_link` or `lead_gen_form_id`.
  Not `instagram_actor_id` (rejected: Meta replaced it with `instagram_user_id`).

An Instagram-only post does NOT need to be on Facebook too: this is the call for it. If the user
asked for the existing post, never rebuild it as a new ad with the same video or image — that
loses the post's engagement. If Meta rejects the call, report its `meta_code` / `meta_subcode`
and ask before offering a new ad instead.
