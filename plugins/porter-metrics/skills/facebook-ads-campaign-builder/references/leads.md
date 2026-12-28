# Leads

### LEADS with an instant form — the deltas over the master flow

**Discover:** `page_id` (`facebook_ads.page_list`), city keys (`facebook_ads.geolocation_search`
with `location_types:"city"`), a reusable form (`facebook_ads.leadform_list`). The form needs the
CLIENT's own privacy policy URL (it must answer 200): the leads are their customers' personal
data, so never fill in another company's policy — Porter's included. If the brief does not give
it, ask for it in the plan. Also the brand's real site for `link`.

**Form** (skip if a same-name form exists) — `facebook_ads.leadform_create`:

```json
{"page_id": "<page_id>", "name": "Example Store - Lead Form",
 "questions": [{"type": "FULL_NAME"}, {"type": "EMAIL"}, {"type": "PHONE"},
   {"type": "CUSTOM", "key": "business_type", "label": "Tipo de negocio",
    "options": [{"value": "Restaurante", "key": "restaurante"}, {"value": "Retail", "key": "retail"}]}],
 "privacy_policy_url": "https://example.com/politica-privacidad",
 "follow_up_action_url": "https://example.com/gracias"}
```

One form serves every ad set. Question rules and name collisions: `references/params-lead-form.md`.

**Campaign:** `objective: OUTCOME_LEADS`, `special_ad_categories: ["NONE"]`,
`is_adset_budget_sharing_enabled: false`, `PAUSED`.

**Each ad set:**

```json
{"campaign_id": "<campaign_id>", "name": "CO - Restaurantes - Bogotá",
 "optimization_goal": "LEAD_GENERATION", "billing_event": "IMPRESSIONS", "destination_type": "ON_AD",
 "promoted_object_page_id": "<page_id>", "daily_budget_amount": 50000,
 "targeting_cities": [{"key": "<key from geolocation_search>", "radius": 25, "distance_unit": "kilometer"}],
 "targeting_age_min": 25, "targeting_age_max": 55, "status": "PAUSED"}
```

`50000` is the user's COP amount as said — never ×100. No `promoted_object_lead_gen_form_id`.

**Each ad:**

```json
{"name": "Example Store - A", "adset_id": "<adset_id>", "page_id": "<page_id>",
 "message": "¿Tienes un restaurante? Agiliza tus pedidos.", "headline": "POS para restaurantes",
 "image_hash": "<hash>", "cta_type": "SIGN_UP", "lead_gen_form_id": "<form_id>",
 "link": "https://example.com/sistema-pos", "status": "PAUSED"}
```

`link` is required even here (2061015) and must be external (facebook.com → 1815316); the CTA
opens the form. `SIGN_UP` is the safe CTA.
