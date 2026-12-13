---
name: healthcare-ownership
description: "Traces organization ownership, enrollment and change-of-ownership evidence for diligence, policy research, reporting and procurement questions."
---

# Reconstruct an ownership timeline

Resolve the correct provider using `healthsignal_search_hospitals` and `healthsignal_get_hospital`. Preserve the exact six-character CCN, state and legal identity. Query `healthsignal_get_evidence` separately for `enrollment`, `organization_owners` and `ownership_changes`. Page through each result. Only organizational owner records are included.

Build a dated table with entity, identifier, relationship, effective date, evidence and limitation. Keep the following separate.

1. A CMS ownership category describes a facility classification.
2. An enrollment connects an enrolled organization with its reported location and identifiers. Multiple NPIs can occur.
3. A self-reported PECOS organization may be a direct owner, indirect owner, manager or another role. Quote the role and use percentages only when stated. Do not add overlapping interests.
4. A change event has a buyer, seller, direction and effective date. A CCN may change. Preserve both sides without assuming continuity.
5. An AHRQ association from `healthsignal_get_system` records the 2023 system relationship and may predate a transaction.

If evidence differs, show the competing accounts by date and seek a current regulator record, filing or official announcement when available. Do not claim current ultimate control, independence, authority to purchase or the absence of a transaction from an incomplete record. Cite `healthsignal_sources` for each file and distinguish publication date from effective date.
