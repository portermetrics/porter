# Creative assets

### Creative assets (create once, reference by resource name)

Each is `execute_action(action="google_ads.<verb>", account_id=<ref>, params={...})`.

- **A file on the user's computer:** `prepare_upload(purpose="public_url", path="<file name>")` hosts it and
  returns an `asset_url` to use as its URL.
* **google_ads.asset_create_text** → TEXT asset (PMax headlines ≤30, long headlines
  ≤90, descriptions ≤90, business name ≤25).
* **google_ads.asset_create_youtube_video** → YOUTUBE_VIDEO asset from an existing
  YouTube video id. Google Ads cannot upload video bytes — the video must already
  be on YouTube (public/unlisted).
* **google_ads.asset_create_media_bundle** → MEDIA_BUNDLE (HTML5 ZIP) for App /
  HTML5 Display.
* Extensions: `google_ads.asset_create_sitelink` / `_callout` / `_structured_snippet` /
  `_call`, then `google_ads.asset_link_to_campaign` / `google_ads.asset_link_to_adgroup`.

### Image spec gotcha (Responsive Display Ads)
RDA enforces exact aspect ratios on its image slots (landscape 1.91:1, square 1:1,
logo 1:1). A landscape image that isn't precisely 1.91:1 is rejected with
`ASPECT_RATIO_NOT_ALLOWED`. Demand Gen multi-asset ads are more forgiving with the
same images. Use assets that match the slot ratio exactly.
