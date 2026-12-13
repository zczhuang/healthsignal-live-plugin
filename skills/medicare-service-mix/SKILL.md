---
name: medicare-service-mix
description: "Maps Medicare inpatient service volume, DRGs and payments for service-line directors, operators, payers, researchers and medical technology teams."
---

# Quantify published inpatient activity

Use `healthsignal_inpatient_services` for a specific hospital CCN, system ID or geography. Keep leading zeros in DRG codes. For a service phrase, inspect returned DRG descriptions first, list inclusions and exclusions, then query exact codes. Never silently equate a keyword with a specialty or procedure.

Report the 2024 Original Medicare fee-for-service inpatient population, the IPPS hospital restriction and CMS suppression for provider–DRG cells with 10 or fewer discharges. A missing code can mean suppressed or out of scope. Avoid claims about Medicare Advantage, outpatient work or all-payer market size.

- Rank by reported discharges. Count distinct hospital CCNs across codes. Follow every page required for a custom sum or use the tool's full filtered totals. Check whether a tie crosses the last displayed row.
- If asked for an average payment across rows, weight each published average by its matching discharge count. Exclude missing payments from both sums, disclose exclusions and round last. Distinguish Medicare payment from charges, total payment and cost.
- For share, use the same code set, year, geography and reporting frame in both queries. Describe it as share of published discharges. A provider location does not identify where patients live.
- Use `healthsignal_get_system` for historical network context and qualify any rollup as a mapped subset.

Return the code definition, top providers, volume, coverage and source links from `healthsignal_sources`. For an operations question, identify the internal capacity measure still needed before acting.
