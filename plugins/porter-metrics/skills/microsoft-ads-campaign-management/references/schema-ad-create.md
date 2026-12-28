# Schema ad create

### Schema — `microsoft_ads.ad_create` (Responsive Search Ad)

Microsoft assembles the best combination of assets per query, like Google RSA.
**Required**:
- `ad_group_id` (integer) — parent ad group.
- `headlines` (array of 3–15 strings, ≤30 chars each).
- `descriptions` (array of 2–4 strings, ≤90 chars each).
- `final_urls` (array) — landing page URL(s), usually one.
- Headers `CustomerId`, `CustomerAccountId`.

**Optional**
- `path1` / `path2` (≤15 chars) — display-URL path segments (`path2` needs `path1`).
- `status` — `Active` | `Paused` (default `Paused`).

Porter converts each headline/description string into Microsoft's
`AssetLink` → `TextAsset` shape automatically — pass plain strings. Response:
`AdIds` (array) — read `[0]`.
