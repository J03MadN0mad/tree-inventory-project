# Changelog

All notable changes to this project's schema and methodology are tracked here. Format loosely follows [Keep a Changelog](https://keepachangelog.com/): dated, human-readable, newest first.

## Pending
- First live run of the ArcGIS Pro workflow against the real mastersheet (with coordinates), including the first location-correction test and the first set of validation checks run with ArcGIS Pro tools
- After that run: update the status lines of the drafted procedures in `gis/arcgis_pro_workflow.md` (Sections 0 and 4) from "not yet run" to the verified date and ArcGIS Pro version

## [2026-12-17]
### Added
- `docs/SCHEMA.md` v3: `Orig_Latitude`, `Orig_Longitude`, and `Coord_Edit_Date` (lineage for corrected locations); `Imagery_Corrected` added to the `Collection_Method` domain; rules for `Tree_ID` re-padding, `Tag_ID` `"None"`, and `New_2025` as a fixed label
- ArcGIS Pro workspace setup (`gis/arcgis_pro_workflow.md` Section 0), data-flow rules (raw → clean → feature class → export), and a coordinate-correction procedure (Section 4; drafted from Esri documentation, not yet run)
- Appendix A in `protocols/point_validation_SOP.md` describing the archived ArcPy script and how to recover it
- `⚫ Discontinued` status in `PROJECT_STATUS.md`
- Troubleshooting entries for lost leading zeros, text encoding, Excel serial dates, and species spelling (`gis/database_development_workflow.md` Section 7)

### Changed
- The WGS 84 feature class is now the single authoritative dataset; the mastersheet is a dated export (`tree_inventory_YYYY-MM-DD.csv`) generated from it (`docs/SCHEMA.md` Data Governance Rules, `gis/README.md`, `gis/database_development_workflow.md`, `gis/data_integration_checklist.md`)
- `Duplicate_Candidate` is now set by the ArcGIS Pro duplicate check (Find Identical) instead of the ArcPy script
- `docs/data-dictionary.md`, `docs/overview.md`, `PROJECT_STATUS.md`, and the `gis/` docs updated to match

### Removed
- `scripts/point_validation_toolkit.py` (discontinued due to project time constraints). It was never run against real data and is preserved in git history (see SOP Appendix A)
- Objectives 5, 6, and 7 and the Garmin GPSMAP 65s hardware workflow marked `⚫ Discontinued` for this cohort. No documentation was deleted; it stays for a future cohort

## [2026-09-18]
### Fixed
- `SCHEMA.md`'s Tree_ID Format Examples corrected to match the real mastersheet (0001 / UT-001), replacing placeholder examples that didn't reflect actual data.

## [2026-09-11]
### Added
- `Collection_Method` field added to SCHEMA.md -- records phone vs. Garmin GPSMAP 65s per point, enabling Objective 1's device-accuracy comparison

## [2026-07-20]
### Added
- Initial repository scaffold: README, project status tracker, license, citation file
- Full project overview populated from the project proposal (`docs/overview.md`)
- Reconciled data dictionary resolving conflicts across `SCHEMA.md`, `Field_Guide_Reference.md`, and the live MASTERDATASHEET (`docs/data-dictionary.md`)
- GPS best practices cheat sheet, including a new Garmin GPSMAP 65s hardware workflow section (`protocols/gps_best_practices_cheat_sheet.md`)
- Field data collection protocol, formalized from the existing team workflow (`protocols/field_data_collection_protocol.md`)

### Changed
- Point validation methodology and script rewritten to populate the schema's own `Status` field (rather than a separate custom field), using real field names and the schema's own GPS accuracy tiers (`protocols/point_validation_SOP.md`, `scripts/point_validation_toolkit.py`)
- SCHEMA v2, retiring Field_Guide_Reference.md, adding REFERENCES.md
- Decision on adding the recommended `Duplicate_Candidate` Status value to the live schema changed to resolved
