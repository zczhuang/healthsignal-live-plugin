---
name: hospital-territory
description: "Plans a vendor's hospital territory, ranks health systems by matched facilities and sizes a territory using explicit inclusion criteria. Use for SDR, sales operations and account planning."
---

# Plan a hospital territory

Use HealthSignal Live. Set the geography and target criteria first. Apply requested exclusions such as existing customers only when supplied. Use a plain rubric with measurable requirements, preferences and unknowns. Avoid weighted pain scores.

1. Use `healthsignal_search_hospitals` with the two-letter state, requested hospital type, emergency services or minimum reported beds. Summarize the full denominator. A bed threshold excludes missing reports. Run a second query without the threshold to quantify the excluded population, separating known smaller sites from unknowns when possible.
2. Apply identical filters to `healthsignal_rank_systems`. Use qualifying hospitals including unmapped sites as the denominator for each system's footprint. Never add group counts to site counts. Use exact system_id to inspect matching hospitals. Keep unmapped sites visible and avoid calling them independent.
3. Page to completion before reporting an exhaustive list. For a top N, check the next page for ties and name the tie rule. Multi-state territories require one query per state and aggregation by stable ID across all matching groups. Deduplicate CCNs before counting. State when results are a sample.
4. Present the best starting accounts with evidence and a discovery question per account. Separate system-level context from sites that actually qualify. Include an exclusion log for near matches and missing fields. Do not assume a centralized budget.

Link `healthsignal_sources` records and label 2023 AHRQ affiliations and 2024 CMS cost-report beds. Reported capacity is historical. Keep organization-level data only, draft outreach only when requested, and never send messages through this workflow.
