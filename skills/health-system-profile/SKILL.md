---
name: health-system-profile
description: "Builds a health system profile and maps parent evidence, subsidiaries, member hospitals, states and gaps. Use for IDN structure, affiliation rosters, system size and network changes."
---

# Trace a health system

Resolve the name with `healthsignal_search_systems`. Its state is headquarters geography. For an operating footprint in a state, use `healthsignal_rank_systems` on matching hospitals. Never combine systems by display name. Confirm the selected ID and headquarters.

Use `healthsignal_get_system` with the exact system ID and follow member pages until complete when asked for the roster. Keep three counts visible.

- The 2023 AHRQ Compendium total describes the historical system.
- The linked member rows include unmatched hospitals. Identify these by AHRQ member ID even when no CCN exists.
- The matched CMS subset has verifiable provider IDs. Use `healthsignal_search_hospitals` with the exact system_id for its location and bed distribution. Count distinct CCNs and disclose missing data.

Draw the hierarchy as system → member hospital → matched CMS profile. Show each member's source name, state, exact CCN, match status and parent evidence if available. Treat reported corporate parents as a separate relationship. A shared parent label alone cannot establish an intervening subsidiary. Never attach nursing homes, clinics or state campuses through similar names.

For changed or disputed affiliations, inspect `healthsignal_get_evidence` for `ownership_changes` and `organization_owners`. Include event dates and directions. Verify current status against dated announcements or filings when possible. State where current control or purchasing authority remains unresolved.

Close with a source-linked footprint, missing links, and differences between the historical and matched populations. Distinguish published system financial totals from a sum of matched hospital reports. Cite the system and linkage sources separately using `healthsignal_sources`.
