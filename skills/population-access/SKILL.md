---
name: population-access
description: "Studies facility distribution, rural access and care infrastructure for public health, policy, payer network and community planning. Use for counts, geographic comparisons and coverage gaps."
---

# Map provider supply

Define geography, care setting, reporting unit and period. Use `healthsignal_market_summary` for one setting and grouping at a time. Supply a state for county analysis. Inspect totals and missing categories before comparing places. For a count at an exact ZIP, use `healthsignal_search_facilities` and its full matching total. Use `healthsignal_search_hospitals` for emergency-service availability as reported.

- Keep hospital CCNs, state campuses, agency enrollments and other facility records in separate columns. Do not add them as unique physical locations. Search `fqhc` and `rural_clinic` independently. A rural clinic designation and a rural geography code describe different things.
- Confirm locations with the source records. Missing county is unknown. A headquarters, agency office or reported address does not establish a service radius, insurer network participation or patient access.
- For population rates, use a separately cited Census population denominator at a matching geography and period. Join by validated geographic codes. Show the calculation. Without a denominator report counts only.
- For underserved-area claims, look up a matching current HRSA designation when possible. A small count alone cannot establish shortage status. Avoid inferring demand from bed counts.

Present a ranked table, the numerator and denominator definitions, missingness and an interpretation limited to the evidence. Cite releases from `healthsignal_sources`. State whether a zero reflects confirmed coverage with zero matches or an absent dataset.
