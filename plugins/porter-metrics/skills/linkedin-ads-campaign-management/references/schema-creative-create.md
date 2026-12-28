# Schema creative create

### `linkedin_ads.creative_create`

A creative is the ad: it links a campaign to a piece of content. Pass the signed
`account_id` ref to `execute_action`.

Required: `campaign` — `urn:li:sponsoredCampaign:<id>`; AND `content` — the content
URN to render (an existing share/UGC post: `urn:li:share:<id>` /
`urn:li:ugcPost:<id>`). Both are required: LinkedIn 422s with `/content :: field is
required` if content is omitted. Pass `content` as the plain URN string: Porter
nests it server-side into the union LinkedIn expects (`{"reference": urn}`), so do
NOT build that object yourself. `intendedStatus` defaults to **DRAFT** (enum:
ACTIVE, PAUSED, DRAFT).

The new creative id comes back as `id` in the response body, as a URN
(`urn:li:sponsoredCreative:<id>`), unlike campaigns and groups which return the bare
number. `linkedin_ads.creative_get` / `creative_update` / `creative_delete` accept
`creative_id` as the bare number, the URN or the encoded URN — Porter normalizes it
to the encoded URN LinkedIn keys creatives by.

> The creative must reference an EXISTING post URN as `content` — there is no
> single-call action to author the underlying Direct Sponsored Content inline.
> Create/identify the share/UGC post first, then pass its URN here.

### `linkedin_ads.creative_update`
Partial update — only `intendedStatus` is mutable (enum: ACTIVE, PAUSED,
ARCHIVED, PENDING_DELETION); typically used to activate/pause the ad. LinkedIn only
allows ACTIVE → PAUSED once `review.status` is `APPROVED`; while the creative is under
review it answers 400 `TRANSITION_CONDITIONALLY_NOT_ALLOWED` ("transition is not
allowed from ACTIVE to PAUSED if reviewStatus is not set to APPROVED") — pause the
campaign instead (`campaign_update` status PAUSED) until the review clears. The
`campaign` and `content` are bound at creation. `linkedin_ads.creative_delete` works only
on a DRAFT/processing-failed creative — otherwise set `PENDING_DELETION` via update.
