# Several images or videos

### Route by intent — carousel and DCA are different products

| The user said | Build |
|---|---|
| swipeable cards, carrusel, "que pueda deslizar" | **Carousel** — `child_attachments` |
| dynamic creative, DCA, Advantage+, "que Meta optimice cuál mostrar", several videos | **DCA** — `image_hashes` / `video_ids` |
| a specific asset per placement (1:1 feed, 9:16 stories / reels) | **Per-placement (PAC)** — `dca_images` / `dca_videos` + `asset_customization_rules` |
| "varias imágenes", no preference | ask, or DCA if the goal is performance |

Upload every asset first (`facebook_ads.image_upload` / `facebook_ads.video_upload`; a public `url`
works).

**Carousel** — `facebook_ads.ad_create` with `child_attachments` (2-10 cards
`{link, name, description, image_hash, call_to_action: {type, value: {link}}}`). Normal ad set.

**DCA** — the ad set is created with `is_dynamic_creative: true` (otherwise 1885998). Then
`facebook_ads.ad_create` with `image_hashes: [h1, h2, h3]` and/or `video_ids: [v1, v2]` (several
videos ARE supported — never tell the user otherwise), copy variants `dca_bodies`, `dca_titles`,
`dca_descriptions`, `dca_call_to_action_types`, and ALWAYS `dca_link_urls:
[{"website_url": "https://brand.com/"}]` (else 1885373, lead ads included). One ad per DCA ad set
(1885553). Porter sets the single ad format (`SINGLE_IMAGE` / `SINGLE_VIDEO`); with images AND
videos together it uses `AUTOMATIC_FORMAT` — no need to set `dca_ad_formats`.

**DCA lead ad** — pass `lead_gen_form_id` on the ad as usual; Porter binds it into the asset feed
(without it: 3390001). Ad set: `is_dynamic_creative: true`, `LEAD_GENERATION`, `ON_AD`.

**Per-placement (PAC)** — the ad set must NOT be dynamic creative (`is_dynamic_creative`
false / omitted; a DCA ad set refuses PAC with 1885702). Ad params:
- `dca_images: [{"hash": "<square>", "adlabels": [{"name": "square"}]}, {"hash": "<vertical>",
  "adlabels": [{"name": "vertical"}]}]` (videos: `dca_videos` `[{video_id, adlabels,
  thumbnail_hash}]`).
- `asset_customization_rules`: one rule per placement group plus a catch-all LAST rule with only
  `publisher_platforms`:
  `[{"customization_spec": {"publisher_platforms": ["facebook","instagram"], "facebook_positions": ["story"], "instagram_positions": ["story","reels"]}, "image_label": {"name": "vertical"}, "priority": 0}, {"customization_spec": {"publisher_platforms": ["facebook","instagram"]}, "image_label": {"name": "square"}, "priority": 1}]`
  (`video_label` for videos; image and video labels can be mixed).
- `dca_bodies` / `dca_titles` / `dca_call_to_action_types` / `dca_link_urls` as in DCA. The ad
  set must target the placements the rules name, and IG placements need a real
  `instagram_actor_id` (1772103).

**Verify** with `facebook_ads.object_read` `fields: "name,creative{id,asset_feed_spec,object_story_spec}"`:
`asset_feed_spec` holds the assets; PAC reads back `optimization_type: PLACEMENT`.

If `image_hashes` is missing from `facebook_ads.ad_create`'s `params_schema` in some environment,
say so and offer a carousel — never invent `asset_feed_spec`.
