---
name: vendor-account-brief
description: "Turns a vendor's product and target customer into a hospital or health system opportunity brief, buyer-role map, qualification questions and evidence-based outreach draft."
---

# Evaluate a vendor opportunity

Start from the user's product, buyer, geography and constraints. If the use case is unclear, ask what operational outcome the vendor promises. Use a supplied product brief as a hypothesis. Never imply that a hospital has expressed interest.

Resolve the target through `healthsignal_search_systems` and `healthsignal_get_system` or `healthsignal_search_hospitals` and `healthsignal_get_hospital`. Confirm which sites are in scope. Use a different evidence test for each buyer.

| Buyer | Evidence to pull | Example discovery question |
| --- | --- | --- |
| CIO or integration lead | `healthsignal_technology` for product and year, then `healthsignal_get_evidence` for interoperability | Which modules and interfaces are in production today? |
| CNO or workforce lead | Published service mix from `healthsignal_inpatient_services` and current official job postings if available | Which roles limit throughput, and how is that measured? |
| CFO or revenue cycle | Period-matched cost reports and spending evidence | Which payer and expense categories would fund a pilot? |
| Quality or operations lead | Specific dated experience, safety or timely measures with denominators | Which improvement programs already address this measure? |
| Procurement | System roster and organization ownership roles | Which decisions require local versus system approval? |

Give the strongest supporting fact and strongest counterevidence for each fit hypothesis. Rank by explicit requirements met, with gaps separate. Include one falsifiable pilot outcome and the internal data needed to measure it. Never infer a vacancy, budget, renewal, vendor displacement, regulatory penalty or intent from a proxy.

Cite source links and dates from `healthsignal_sources`. For outreach, draft a concise question grounded in a verified public fact. Use role names unless an official source verifies a current individual. Do not guess emails or send anything.
