# Schema keyword create

### Schema — `microsoft_ads.keyword_create`

Add ONE keyword per call (loop for a list). **Required**:
- `ad_group_id` (integer) — parent ad group.
- `text` (string, ≤100 chars) — the keyword phrase. Do NOT add match-type syntax
  (no `"phrase"` quotes, no `[exact]` brackets) — use `match_type` instead.
- `match_type` (enum) — `Broad`, `Phrase`, or `Exact`.
- Headers `CustomerId`, `CustomerAccountId`.

**Optional**
- `bid_amount` (number) — keyword-level CPC bid (decimal), overrides the ad group bid.
- `status` — `Active` | `Paused` (default `Active`).
- `final_urls` (array) — keyword-level landing page(s).

Response: `KeywordIds` (array) — read `[0]`. `text` and `match_type` are
IMMUTABLE: to change either, delete the keyword and recreate it (Microsoft does
not allow editing them on `microsoft_ads.keyword_update`).
