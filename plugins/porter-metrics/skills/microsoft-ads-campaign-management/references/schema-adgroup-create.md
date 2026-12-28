# Schema adgroup create

### Schema — `microsoft_ads.adgroup_create`

**Required**
- `campaign_id` (integer) — parent campaign (from `microsoft_ads.campaign_create` →
  `CampaignIds[0]`).
- `name` (string) — ad group name.
- Headers `CustomerId`, `CustomerAccountId`.

**Optional**
- `status` — `Active` | `Paused`. Default **`Paused`**.
- `cpc_bid` (number) — default CPC bid, decimal (e.g. `1.50`). NO micros.
- `start_date` / `end_date` — `M/D/YYYY` (e.g. `1/1/2025`). `start_date` is set at
  create (not exposed on `microsoft_ads.adgroup_update`).
- `language` (string) — e.g. `English` (set at create).
- `network` (enum) — `OwnedAndOperatedAndSyndicatedSearch` (default behaviour),
  `OwnedAndOperatedOnly`, or `SyndicatedSearchOnly`.
- `bid_strategy_type`, `ad_rotation` (`OptimizeForClicks` | `RotateAdsEvenly`).

Response: `AdGroupIds` (array) — read `[0]`. Add keywords + an RSA next.
