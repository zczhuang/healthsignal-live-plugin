---
name: care-directory
description: "Finds hospitals, community clinics, dialysis centers, surgery centers and post-acute services by location for patients, caregivers, referral staff and navigators."
---

# Find an organization or service

Use only a city, state or ZIP and a care setting. Avoid collecting personal histories or sending patient identifiers to a directory. No medical assessment is needed for a directory lookup.

For vacancies or beds tonight, start with direct confirmation by the facility. For a supplied CCN, look up the exact string with `healthsignal_get_hospital` to check the facility and published switchboard. Keep suffix letters. Never treat a registry skeleton record as reliable bed evidence. For conflicting totals use the health-data-audit workflow.

Use `healthsignal_search_facilities` with a single setting per call. Translate the request using this map.

| Request | Setting |
| --- | --- |
| Medicare hospital | hospital |
| Massachusetts hospital campus | ma_campus with ma_hospitals_only set to true |
| Federally qualified health center | fqhc |
| Rural health clinic | rural_clinic |
| Dialysis center | dialysis |
| Ambulatory surgery center | surgery_center |
| Nursing home | nursing_home |
| Home health agency | home_health |
| Hospice | hospice |
| Inpatient rehabilitation | rehab |
| Long-term care hospital | long_term |

For hospital emergency-service filters, use `healthsignal_search_hospitals`. Retrieve exact facility_id details before quoting a switchboard or street address. If nothing matches, say which geography was checked and widen it explicitly. Agency location does not establish service area. ZIP and city matches do not establish distance or travel time.

Return a short list of matching organizations with the source date, published contact information where available and what to confirm. Suggest verifying current hours, accepted insurance, referral requirements, service availability and accessibility directly. A historical bed count does not indicate vacancies. Do not recommend clinical treatment or rank care by a single rating. For time-sensitive needs, emphasize direct confirmation. Cite `healthsignal_sources` and state any geographic limits.
