---
name: hospital-quality-review
description: "Compares hospital quality, safety, outcomes, patient experience and access measures for quality officers, nursing leaders or researchers. Use for peer benchmarks or metric investigations."
---

# Compare a defined quality measure

Choose the clinical or operational question, population and measurement window before choosing peers. Match hospitals by exact CCN from `healthsignal_search_hospitals`. Use `healthsignal_compare_hospitals` for the peer list, then `healthsignal_get_evidence` for each requested domain.

| Question | Domain | Interpretation check |
| --- | --- | --- |
| Patient survey | experience | Distinguish star rating from answer percentage and response rate. |
| Healthcare-associated infection | safety | Identify the infection and whether the figure is a standardized ratio or count. |
| Complications and mortality | outcomes | Report the risk-adjusted measure, condition and comparison category as supplied. |
| Repeat visits | visits or readmissions | Keep the comparison group and program-specific excess ratio separate. |
| Waiting time or process | timely | Check minutes versus percentages and metric direction. |
| Obstetric indicators | maternal | Verify the eligible population and exclusions for each indicator. |
| Program results | hac or purchasing | Report the program year and actual indicator. Avoid estimating deductions. |

Use the exact measure ID, unit, period, denominator or sample, comparison label and footnotes in the analysis. If the measure is specified, pass its case-sensitive code as `measure_id`. Otherwise page through the domain for one hospital first, identify the right code and repeat that query for the other hospitals. For example, use `experience` and `H_STAR_RATING` for the summary survey star rating. If definitions differ materially, present separate rows and explain why a rank would mislead. Never convert missing, suppressed or too-few cases into zero. Do not average stars or ratios across a system.

Return a table of comparable observations, exclusions and one or two follow-up checks. Cite `healthsignal_sources` and the measure period. Describe associations only. The database cannot establish causes, individual patient risk or the right clinical treatment.
