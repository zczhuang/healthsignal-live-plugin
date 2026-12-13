---
name: hospital-finance
description: "Analyzes annual CMS hospital cost reports, utilization and financial trends for finance teams, strategy leaders, researchers and investors. Use for period-matched benchmarking and diligence."
---

# Analyze hospital cost reports

Use `healthsignal_get_hospital` for each confirmed CCN. Retrieve the actual report identifiers, fiscal start and end dates, reported beds, discharges, net patient revenue and operating expense. Use `healthsignal_sources` for cost report vintages. The dataset year can differ from a report's fiscal end year.

- Preserve raw amounts in dollars and give readable units. Confirm sign conventions before calculating differences. Report missing values as unknown.
- For annual changes, pair comparable periods with the same facility scope. Show the dates and absolute change. Compute percentage change only for a positive baseline. Flag short periods, changes of control and shifts in campuses.
- For ratios, disclose the numerator and denominator exactly. For example, net patient revenue divided by reported discharges includes revenue from other activity. It is an operating proxy. Never describe it as inpatient reimbursement.
- Never call the difference between net patient revenue and operating expense an operating margin. Other operating revenue and accounting adjustments can matter. A cost report cannot establish liquidity, debt coverage, solvency or an investment thesis.
- If system-wide analysis is requested, use `healthsignal_get_system` to establish scope. Keep consolidated audited statements and sums of available member cost reports distinct. State matched members, included periods and missing members. Avoid double counting.

Check `healthsignal_get_evidence` for ownership changes or spending when relevant. A Medicare spending index has a different population from all-payer revenue. End with the most decision-relevant missing document, such as a dated audited statement, and source links.
