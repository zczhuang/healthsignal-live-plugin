---
name: health-it-market
description: "Researches hospital software, EHR vendors, product footprints, interoperability and reported technology overlap for IT teams, digital health vendors and analysts."
---

# Research reported health IT

Use `healthsignal_technology` with developer or product, optional geography, CCN or system ID and an explicit program year. For a known hospital first confirm the CCN via `healthsignal_get_hospital`. For technology changes, query 2023 and 2024 separately.

Count unique hospitals, then unique developers and products per hospital. Several certified modules can share a developer, and one hospital may report several developers. Avoid adding overlapping vendor counts. Report matching hospitals, hospitals with any reported product and the full relevant hospital population separately. Use complete pagination for a custom cohort. For a two-year adoption comparison, identify reporters present in both years.

Show the developer, product, year, identifier supplied and facility. Preserve original names when grouping likely vendor aliases. Allow the user to review any alias mapping. Use `healthsignal_get_evidence` with domain `interoperability` to check program evidence separately. Do not use a certification ID from a later year to confirm an earlier product.

An attested module is evidence of a historical report. Product utilization today, primary EHR designation, contract dates, exclusivity, spend and replacement plans need independent verification. A missing row is unknown. Cite the ONC linkage and CMS dataset records from `healthsignal_sources`. For competitive research, finish with one question that could disprove the working interpretation.
