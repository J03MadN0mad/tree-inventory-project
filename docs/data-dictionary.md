# Data Dictionary — Reconciled Schema

**Last updated:** 2026-12-16

**Status:** Living document. This reconciles three internal sources that disagree with each other in places: `SCHEMA.md` (the designated authoritative schema), `Field_Guide_Reference.txt` (an older field reference), and the column headers of the legacy MASTERDATASHEET (now the frozen legacy input). This document states which one takes authority, as part of the GIS Protocol Standardization deliverable (Objective 4).

**Authority after the GIS cutover:** from the moment data is loaded into ArcGIS Pro, the WGS 84 feature class is the single source of truth (`gis/database_development_workflow.md`, Core Principle). `SCHEMA.md` defines what a valid record looks like; this document records where sources disagreed and how each disagreement was resolved. Spreadsheets are dated exports from the feature class, not a second master.

## Fields currently active in the dataset

These are the column headers of the legacy MASTERDATASHEET. They become the feature class fields when the data is loaded into ArcGIS Pro.

| Field | Type / Units | In `SCHEMA.md`? | In `Field_Guide_Reference.txt`? | Notes |
|---|---|---|---|---|
| `Tree_ID` | Text, unique, permanent | ✅ | ✅ | Primary key. Never reassigned. Keep as text. Observed formats in the current data: plain integers (`1`, `289`) and `UT-###` for untagged trees. Convention to be confirmed in `SCHEMA.md`. |
| `Tag_ID` | Text | ✅ | ✅ | Physical tag number. `"None"` if missing, per the schema. The current data leaves it blank for untagged (`UT-###`) trees; convention to be confirmed. |
| `Species` | Text, scientific name | ✅ | ✅ | e.g. *Acer saccharum* |
| `Common_Name` | Text | ✅ | ✅ | Optional, public-facing |
| `DBH_in` | Float | ✅ | ⚠️ conflict | **See "Resolved conflict #1" below** |
| `Condition` | Text, domain-controlled | ✅ (as `Condition`) | ⚠️ named `Health` | Good / Fair / Poor / Dead / Remove |
| `Latitude` / `Longitude` | Float, decimal degrees, WGS 84 | ✅ | ✅ | Must always equal the point's geometry. After a point is moved, refresh these columns (see "Coordinate corrections and lineage"). |
| `Altitude_m` | Float, meters | ✅ | — | |
| `GPS_Accuracy_m` | Float, meters | ✅ | — | **See "Resolved conflict #2" below** |
| `Perpendicular_Height_m`, `Inclination_deg`, `Inclined_Height_m` | Float | ✅ | ⚠️ Field_Guide only has flat `Height_m` | `SCHEMA.md`'s lean-adjusted model is more precise and is what's actually live. Treat `Field_Guide_Reference.txt`'s simpler version as outdated. |
| `Crown_Width_m`, `Crown_Base_Height_m` | Float, meters | ✅ | — | |
| `Date`, `Time` | Date / Text | ✅ | — | Observed in legacy data: text dates, Excel serial numbers, and mixed 12-hour/24-hour times. Standardized format to be confirmed in `SCHEMA.md`. |
| `Notes` | Text | ✅ | — | Currently also carries surveyor name and structured comments as free text. May be removed from public-facing datasets for privacy (see "Privacy" below). |
| `Photo` | Text (path/URL) | ✅ (as `Photo`) | ⚠️ named `Photo_URL` | The legacy sheet uses `Photo`. Contains file names, and the placeholder `Unverified` on a few records. |

> **Note:** `SCHEMA.md` was created after the first two in-situ community data collection days (Dec. 2025 & April 2026).

## Fields defined in the schema but NOT yet populated

| Field | Defined in | Status |
|---|---|---|
| `Status` | `SCHEMA.md` (marked **Required**) | The column exists in the legacy sheet header, but every value is blank. This is the biggest gap between the schema-as-written and the schema-as-lived. Populated by the validation checks (`protocols/point_validation_SOP.md`) and by field confirmation. |
| `Surveyor_Name` | `SCHEMA.md` | The column exists but is blank. The name is still embedded as the first line of `Notes` per the in-field collection protocol (e.g., "Team A, LEAD"). Worth eventually splitting out, but not urgent. May be removed from public-facing datasets (see "Privacy"). |
| `Collection_Method` | `SCHEMA.md` | The column exists but is blank. Records the device or method that produced the point's **current** coordinates (smartphone GNSS vs. Garmin GPSMAP 65s, per `gps_best_practices_cheat_sheet.md` Section 6). **Added value: `Imagery_Corrected`**, for a location moved after remote verification (`point_validation_SOP.md` Section 5). If the existing domain already has an equivalent value, use that instead. |
| `Orig_Latitude`, `Orig_Longitude` | `SCHEMA.md` (added 2026-12-16) | Float, decimal degrees, WGS 84. Not present yet. Created in the feature class at the first coordinate correction. Holds the coordinates as originally captured. |
| `Coord_Edit_Date` | `SCHEMA.md` (added 2026-12-16) | Date. Not present yet. Created at the first coordinate correction. |

## Fields in `Field_Guide_Reference.txt` that don't appear live or in `SCHEMA.md`

`Genus`, `Condition_Notes`, `Xcoord`/`Ycoord`, `Last_Verified` exist only in the older reference doc. TASK: retire or update `Field_Guide_Reference.txt` to match `SCHEMA.md` (mark done once archived), since the data already tracks `SCHEMA.md` almost exactly.

## Resolved conflict #1 — DBH units

`Field_Guide_Reference.txt` says `DBH_in` is measured in **centimeters**, contradicting its own field name (`_in` = inches) and contradicting `SCHEMA.md`. The field data collection protocol settles it directly: volunteers are instructed to measure trunk diameter and enter it in **inches**. **`SCHEMA.md` is correct. `Field_Guide_Reference.txt` has a units error and should be corrected or retired.**

## Resolved conflict #2 — GPS accuracy has three different numbers, and that's actually fine

Across the documents, "accuracy" appears as ±2 m (project proposal's overall target), ±1–3 m (equipment description), a ≤3 m / 3–5 m / >5 m tier (`SCHEMA.md`), and ≤5 m preferred / retake above 10 m (field collection cheat sheet). Separate what each one is measuring to avoid contradictions:

| Tier | Value | Purpose |
|---|---|---|
| **Collection-time floor** | Retake if reading is worse than ~5 m (10 m hard-stop) | What a volunteer accepts *in the moment*, per the GPS Best Practices Cheat Sheet |
| **Dataset classification** | ≤3 m Verified · 3–5 m Conditional · >5 m Needs correction | How `GPS_Accuracy_m` is interpreted *after* collection, per `SCHEMA.md` |
| **Project-level goal** | ±2 m | The aggregate accuracy target for the finished, defensible dataset, per the project proposal's Measurable Outcomes |

This table itself is the fix and ensures a concrete GPS accuracy scale.

> **Notes:**
> - *Collection-time floor:* ensure the protocol is set and the 10 m hard-stop is strictly followed in situ.
> - *Dataset classification:* 5 m may be too conservative, depending on the future availability of additional GPS units and on how the Garmin 65S validates during the testing phase.

## Coordinate corrections and lineage

When a point's location is corrected after field or remote verification, the edit is made on the WGS 84 feature class (procedure: `gis/arcgis_pro_workflow.md` Section 4). Moving a point changes only its geometry, so the coordinate columns must be refreshed and the original values preserved.

| Field | Role after a correction |
|---|---|
| `Latitude` / `Longitude` | Current coordinates. Always equal to the geometry; refreshed after every edit. |
| `Orig_Latitude` / `Orig_Longitude` | Coordinates as originally captured. Filled the first time a point is corrected; never overwritten afterwards. |
| `Coord_Edit_Date` | Date of the most recent correction. |
| `Collection_Method` | Device or method that produced the current coordinates (for example, a Garmin re-measure, or `Imagery_Corrected`). |
| `GPS_Accuracy_m` | Accuracy of the reading that produced the current coordinates when device-based. What an imagery-corrected point carries is decided in the validation checks in `point_validation_SOP.md`, so an old poor reading doesn't re-flag a corrected point. |

## Status domain addition: `Duplicate_Candidate` (adopted)

`Status`'s original allowed values (`Existing`, `Needs_Verification`, `Missing_Tag`, `New_2025`, `Uncertain_Location`, `Removed`) had no value for **exact or near-duplicate coordinate records**, a real, distinct QA case (the same tree logged twice) that isn't the same as `Removed` (physically confirmed gone). Now adopted:

- **`Duplicate_Candidate`** — flagged by the automated duplicate check in ArcGIS Pro (Find Identical) as a likely duplicate location; requires human review before deletion, never auto-removed.

## One naming inconsistency to fix

`SCHEMA.md` uses `New_2025` as a `Status` value; `Field_Guide_Reference.txt` uses `New_Tree2025`. Pick one; `SCHEMA.md`'s `New_2025`, since that document is designated authoritative.

*Open decision:* whether `New_2025` is a fixed label ("new since the 2022 baseline") or should rotate by year. See `gis/data_integration_checklist.md` Section 7.

## Automated desk-based QA's advantages and disadvantages

A desk-based check (ArcGIS Pro tools run against existing coordinates) can flag *possible* issues (poor recorded accuracy, duplicate locations, missing attributes) but **cannot** confirm field-truth states like `Missing_Tag`, which means a crew physically found the tree but not its tag, a discrepancy only in-situ validation can establish. The checks leave `Status` alone in that case rather than asserting something they can't know, and just note the gap.

## Coordinate system note

Per `SCHEMA.md` and the project proposal: primary storage is WGS 84 (EPSG:4326) decimal degrees, but analysis must happen in the working projection, **UTM Zone 11N (WGS 84)**. Distance-based checks (the duplicate tolerance in Find Identical, boundary and plausibility checks) must run on the UTM 11N working copy, not the raw lat/long storage layer; a tolerance in meters is meaningless against unprojected degrees and will silently misbehave.

The UTM copy is generated from the WGS 84 feature class with the `Project` tool and is never edited by hand. Coordinate corrections are made on the WGS 84 feature class, and `Project` is re-run afterwards (`gis/arcgis_pro_workflow.md` Sections 3 and 4).

## Privacy

`Notes` and `Surveyor_Name` can contain surveyor names. Leave both out of public-facing exports.

## Photo field name resolution

Only the header spelling differs (`Photo` vs. `Photo_URL`). That's a structural naming issue, the same category as the other discrepancies in this file. Resolution: `Photo`, matching `SCHEMA.md` and the legacy sheet.