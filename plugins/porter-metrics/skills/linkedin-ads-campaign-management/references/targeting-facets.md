# Targeting facets

### Targeting facets (flat params on campaign.create / update)

Each `targeting_<facet>` param takes an **array of entity URNs** and maps to a
LinkedIn `urn:li:adTargetingFacet:<facet>`. Porter assembles them into
`targetingCriteria.include.and = [ {or: {<facetURN>: [values]}}, ... ]` — i.e.
different facets are ANDed, values within a facet are ORed.

| Flat param | Facet | Example URN values |
|---|---|---|
| `targeting_locations` | locations | `urn:li:geo:103644278` (United States) |
| `targeting_locales` | interfaceLocales | `urn:li:locale:en_US` |
| `targeting_industries` | industries | `urn:li:industry:4` |
| `targeting_job_titles` | jobTitles | `urn:li:title:100` |
| `targeting_job_functions` | jobFunctions | `urn:li:function:1` |
| `targeting_seniorities` | seniorities | `urn:li:seniority:3` |
| `targeting_skills` | skills | `urn:li:skill:<id>` |
| `targeting_employers` | employers | `urn:li:organization:<id>` |
| `targeting_segments` | segments | `urn:li:adSegment:<id>` (Matched Audiences) |
| `targeting_interests` | interests | `urn:li:interest:<id>` |

**At least one targeting facet is required** to create a campaign.

**Exclusions:** `targeting_exclude_<facet>` (locations, industries, seniorities,
job_functions, employers, segments) builds `targetingCriteria.exclude.or` —
members matching any excluded value are removed. (Earlier connector versions
silently dropped exclusions; current versions apply them.)

**Segments** (`targeting_segments` / `targeting_exclude_segments`) reference
**Matched Audiences** segment URNs (retargeting / uploaded lists / lookalikes),
created in LinkedIn Campaign Manager — not the generic targeting entities.
