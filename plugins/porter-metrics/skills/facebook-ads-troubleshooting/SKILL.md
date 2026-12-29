---
name: facebook-ads-troubleshooting
description: Explain and fix Facebook Ads errors - Meta error codes and subcodes, rejected ad sets, invalid targeting, permission and token problems, rate limits, failed uploads - and tell what Porter cannot do on Facebook. Use when a Facebook or Meta ads action fails or the user pastes an error.
---

# Fix a Facebook Ads error

1. Take the code and the subcode. The useful text is in `error_user_title` and `error_user_msg`.
2. Look the subcode up in `references/error-codes.md` and apply that fix. Do not guess.
3. Fix format problems yourself and retry within the turn. Ask only for missing data, or when the fix changes the objective, the budget or the audience.

| Code / subcode | Fix |
|---|---|
| 190 | The user reconnects the account |
| 2490392 | Add `explore` next to `explore_home` in `targeting_instagram_positions` |
| 2490562 | Remove `video_feeds` |
| 1487079 | Place names instead of keys: look them up with `facebook_ads.geolocation_search` |
| 1487756 | A country plus a place inside it: keep one |
| 1870189 | Advantage+ audience with a maximum age below 65: drop one of them |
| 2909035 | Special category: 18 to 65+, every gender, declared countries |
| 3858492 | Interest exclusions no longer exist: exclude a custom audience |
| 17, 4, 80004 | Rate limit: wait and retry, one write at a time |

After a failed write, check what exists before repeating it, so nothing is duplicated.

## More detail

- `references/error-codes.md`: error codes
- `references/not-supported.md`: not supported

## Checklist

- **Before:** Collect the affected object ID, exact error text, timestamp and last successful action. Inspect account access, parent and child statuses, schedule, review state and budget. For reporting discrepancies check date range, time zone, attribution and event selection.
- **During:** Identify the first failing condition. Distinguish missing permissions, unsupported fields and zero results. Check existing objects before suggesting a retry after a timeout. Never retry a creation blindly.
- **Answer:** Return the error in plain English, evidence, the smallest corrective step and a check that proves recovery. Redact tokens, customer data and payment details.
