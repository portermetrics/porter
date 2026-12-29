# Error codes

### Read the envelope

The actionable text is in `error_user_title` + `error_user_msg`, not `message`. A Porter-side
rejection (unknown param, bad enum, raw budget) names the accepted values — fix and resend.

| code / subcode | Cause | Action |
|---|---|---|
| **190** | Token expired | User reconnects Meta in Porter. |
| **200** | Missing scope (named in the message) | Reconnect granting that scope. |
| **200 / 4841020** | The grant can CREATE in this ad account but not modify what exists: creates succeed, while edit and delete fail, non-transient. | Do not retry and do not rebuild params. Tell the user Porter can create here but not edit or delete; anything already created must be removed in Meta Business Manager; the lasting fix is to re-authorize that ad account with full `ads_management`. |
| **1** or **2** with HTTP 5xx, no subcode | Meta's "retry later". With `is_transient: true` Meta did not apply it, and Porter already retried it once with the same key. Without that flag Meta may have applied it. | Still failing → check first whether it exists (the matching `*_list` by name); only if not, retry with a NEW `client_request_id`. In the build: check that step's object the same way, then keep the `build_id`, preview again and confirm (created steps replay their ids) — never rebuild the campaign by hand. |
| **10 / 2859015** | "Your account is restricted right now": Meta blocked the Facebook profile that authorized the Porter connection from this action (in the cases measured, that profile was refused on every ad account while other profiles created ad sets in the same account; campaigns still worked). `is_transient: false`: it fails the same way on every attempt and with any params. | Do not retry and do not rebuild. Inside THIS turn: relay `failed.meta_message` if present, report what was created (ids; nothing delivers while its campaign is `PAUSED`) and tell the user the block is on that Facebook profile: reconnect the ad account with another Facebook user who has access (`connect_account`), or the profile owner reviews it in Account Quality (https://www.facebook.com/accountquality). If another profile fails the same way, it is the ad account: an admin requests a review at https://business.facebook.com/accountquality. Then resume the build with the same `build_id`. |
| **17 / 4 / 32 / 613 / 368**, **80004 / 2446079** | Rate limit | Retry in this turn with backoff + jitter, twice at most; then stop: report what was created (ids; nothing delivers while its campaign is `PAUSED`) and the exact steps left, and that they can ask you to finish. Never "I'll let you know when it clears". Prevent it: one write at a time per ad account. |
| **272** | Ad rejected by review | Tell the user; edit the creative. |
| billing words | Payment method | User fixes billing in Meta. |
| **100 / 1870227** | Advantage audience flag missing or invalid. Porter sends `0` when the param is omitted, so this means an invalid value was sent | Send `targeting_advantage_audience: 0` (or `1`, per `params-ad-set` in the facebook-ads-campaign-builder skill). |
| **100 / 1870197** | Probably: this campaign (Advantage+ / OUTCOME_SALES, e.g. an `OFFSITE_CONVERSIONS` ad set) rejects manual targeting, i.e. the `targeting_advantage_audience: 0` Porter sends by default. Changing other params does not help; nothing was created | It widens who the budget reaches, so confirm with the user first, then retry `adset_create` once with `targeting_advantage_audience: 1`, keeping `age_max` at 65 or omitted (else 1870189). Still failing → stop and report. |
| **100 / 1870189** | Advantage audience + `age_max < 65` | Use `0`, or drop the age ceiling — per the brief. |
| **100 / 1772103** | "Instagram Account Is Missing" | Pass a real `instagram_actor_id`, or drop `instagram` from the placements. |
| **100 / 2490392** | "You Must Also Select Instagram Explore" | Add `explore` next to `explore_home`. |
| **100 / 2490562** | "Facebook Video Feeds Placement Is Deprecated" | Remove `video_feeds` from the Facebook positions. |
| **100 / 1487079** | Generic invalid targeting: Meta rejects some part of `targeting`, named in `error_user_msg`. Known causes: place NAMES instead of keys; `age_range` (the Advantage+ age suggestion) sent with `advantage_audience: 0` | Read `error_user_msg`. Places → resolve with `facebook_ads.geolocation_search` and resend. Switching Advantage+ audience off → send the ages as `targeting_age_min` / `targeting_age_max`, never `age_range`. |
| **100 / 1487756** | Country plus a place inside it | Drop the overlapping country. |
| **100 / 1487901**, **1885272** | Budget below the minimum | The floor is in the message; raising it changes the plan — confirm with the user. |
| **100 / 1815857** | Bid strategy needs a bid | Use `LOWEST_COST_WITHOUT_CAP`, or ask the user for `bid_value`. |
| **100 / 4834002** | Budget sharing with a campaign budget | `is_adset_budget_sharing_enabled: false`. |
| **100 / 2909060** | `CREDIT` category retired | Use `FINANCIAL_PRODUCTS_SERVICES` (the `facebook-ads-special-categories` skill). |
| **100 / 2909035** | Special-category ad set out of bounds: #2909034 = a targeted country is not in the campaign's `special_ad_category_country`; #2909037 = custom age range | Add the country to the campaign, or target ages 18-65+. |
| **100 / 1815430** | Promoted object missing | Add the `promoted_object_*` the objective needs. |
| **100 / 2061015** | Lead ad without `link` | Add the brand's external URL. |
| **100 / 1815316** | Lead ad `link` on facebook.com | Use an external URL — do not remove `link`. |
| **100 / 3390001** | Lead ad without a form | `lead_gen_form_id` on `facebook_ads.ad_create` (never on the ad set). |
| **100 / 1892063**, code **1** on leadform_create | Standard question has `label` / `key` | Only `{type}` — `params-lead-form` in the facebook-ads-campaign-builder skill. |
| **100 / 1892091** | CUSTOM option missing `value` or `key` | `{value, key}` per option. |
| **100 / 1892019** | Form name exists | Outside the build: reuse its id, or ask the user before a new name (forms cannot be deleted). The build reuses only an ACTIVE form with the exact name, or names the new one `<name> · <6 chars of build_id>`; both appear in the preview the user confirms, and a rename at create time comes back in `warnings` — tell the user. |
| **100 / 1892085** | Form without `follow_up_action_url` | Add the brand's site. |
| **100 / 1815089** | The Page has not accepted Meta's Lead Ads terms | Do not retry; tell the user: a Page admin accepts them once at https://www.facebook.com/ads/leadgen/tos (or pick a Page with `leadgen_tos_accepted: true`; the build reads it). What exists does not deliver (its campaign is PAUSED); after accepting, resume the build with the same `build_id`. |
| **100 / 3858081** | Read `error_user_msg`: it has been reported both as Lead Gen terms not accepted on the Page and as missing EU (DSA) beneficiary / payer | Terms: the user accepts them once (Business Manager → Page → Lead forms). DSA: no params on this connector — escalate; never invent `dsa_*` fields. |
| **3858634** "Advertiser is missing" | Ad set reaching Australia without a verified beneficiary / payer | Pass `regional_regulated_categories` (e.g. `["AUSTRALIA_UNIVERSAL"]`) and `regional_regulation_identities` `{universal_beneficiary, universal_payer}` on `facebook_ads.adset_create` / `adset_update`, or per ad set / in `defaults` of the build. Copy them from an existing ad set of the account (`facebook_ads.adset_list` with `fields=regional_regulated_categories,regional_regulation_identities`) or ask the user; never invent the ids. |
| **100 / 1885501** "use one of these supported click-through and view-through attribution window combinations" | `attribution_spec` not valid for the optimization goal (traffic goals `LINK_CLICKS` / `LANDING_PAGE_VIEWS` only take 1-day click) | Drop `attribution_spec` or send `[{"event_type": "CLICK_THROUGH", "window_days": 1}]` for that ad set. |
| **1 / 1504040** "Attribution window update is no longer supported after adset creation" | `attribution_spec` sent to an existing ad set | Meta fixes the window at create. Create a new ad set with the window the user wants (and pause the old one if they agree); `adset_update` cannot change it. |
| **100 / 1885998**, **1885702**, **1885373**, **1885553** | DCA / PAC structure | `several-images-or-videos` in the facebook-ads-campaign-builder skill. |
| **100 / 1815809** | DCA with repeated variants (same title or text twice) | Keep each title/body once; the build removes repeats itself. |
| **100 / 1443226**, **1443050** | Video thumbnail missing / description on video | `params-ad` in the facebook-ads-campaign-builder skill. |
| **100 / 1487411**, **382 / 1363022** | Image or video format | Convert to JPG / PNG / re-encode. |

### Retries live inside the turn

Your reply ends the turn and nothing brings you back: no timer, no background job. Never promise
to act later ("I'll retry in a minute and let you know"). Retry now, within the turn, or hand over
what exists and what is left.

### Who fixes it

Format and lookup problems are yours: names → keys, country names → ISO-2, a missing flag, a
reused form name. Fix them once the user has approved it and without making the user retype data they already
gave. Ask only for a missing datum (pixel, privacy URL, external site, Page terms) or when the fix
changes the approved plan (objective, budget, structure). Never offer to drop what the user asked
for ("remove the country or the cities") and never invent ids or keys a tool did not return.
