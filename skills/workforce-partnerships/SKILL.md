---
name: workforce-partnerships
description: "Investigates hospital workforce needs, training partnerships and expansion priorities for workforce vendors, educators, talent teams and operations leaders."
---

# Test a workforce partnership hypothesis

Use the supplied role family, program requirements, territory and existing partners. For an exploratory request, start with a few explicitly labeled candidates. Never treat a healthcare system's size as evidence of vacancies.

1. Use `healthsignal_rank_systems` for the relevant markets, then `healthsignal_get_system` to identify member sites and historical affiliations. Keep source counts separate from matched facilities. Ask which partners are already covered if that would change the recommendation.
2. Use `healthsignal_inpatient_services` to check for relevant Medicare activity and `healthsignal_get_hospital` for dated operational scale. Describe only what the data measures. Neither bed volume nor historical discharges establish a staffing gap.
3. When browsing is available and current hiring matters, check official careers pages and workforce program announcements. Record the observation date, location, requisition ID, role and status. Deduplicate reposts and multi-location listings. Separate advertised roles from confirmed vacancies. Without this check, label hiring demand unverified.
4. Compare the user's target roles to training requirements and publicly confirmed internal programs. Check official eligibility rules before making any funding claim. Keep an incumbent partnership as potential counterevidence and a discovery opportunity.
5. Return a short list of sites, confirmed facts, reasons the fit might fail and a role-specific question. For talent teams ask about candidate conversion. For nursing operations ask about supervision capacity. For learning leaders ask about credential completion and placement. Define a pilot metric with a baseline the partner would need to provide.

Use `healthsignal_sources` for the database evidence and link outside evidence separately. Skip composite scores, speculative time-to-fill, invented individual contacts and unsolicited messages.
