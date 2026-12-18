# Data Dictionary — Reconciled Schema

**Status:** Archived *record* rather than an open reconciliation. As of 2026-07-20, `SCHEMA.md` (v2) became the single authoritative schema and `Field_Guide_Reference.md` was formally retired (see its deprecation notice for details). **Updated 2026-12-17:** `SCHEMA.md` is now v3. The authoritative dataset is the WGS 84 feature class; the legacy mastersheet is the frozen legacy input, and later mastersheets are dated exports generated from the feature class (`gis/database_development_workflow.md`, Core Principle). This document preserves the reasoning behind each resolved conflict between `SCHEMA.md`, the now-retired `Field_Guide_Reference.md`, and the legacy mastersheet column headers -- which resolve our GIS Protocol Standardization deliverable.

## Fields currently active in the dataset

These are the column headers of the legacy mastersheet. They become the feature class fields when the data is loaded into ArcGIS Pro.

| Field | Type / Units | In `SCHEMA.md`? | In `Field_Guide_Reference.md`? *(retired 2026-07-20)* | Notes |
|---|---|---|---|---|
| `Tree_ID` | Text, unique, permanent | ✅ | ✅ | Primary key. Never reassigned. Always text; see "Resolved conflict #3" for the format and the re-padding rule. |
| `Tag_ID` | Text | ✅ | ✅ | Physical tag number. `"None"` if missing; a blank on import (for example, for untagged `UT-###` trees) is filled with `"None"`. |
| `Species` | Text, scientific name | ✅ | ✅ | e.g. *Acer saccharum* |
| `Common_Name` | Text | ✅ | ✅ | Optional, public-facing |
| `DBH_in` | Float | ✅ | ⚠️ conflict *(resolved)* | **Resolved 2026-07-20 — see "Resolved conflict #1" below** |
| `Condition` | Text, domain-controlled | ✅ (as `Condition`) | ⚠️ named `Health` *(resolved)* | Good / Fair / Poor / Dead / Remove — naming difference only, resolved 2026-07-20 |
| `Latitude` / `Longitude` | Float, decimal degrees, WGS 84 | ✅ | ✅ | Must always equal the point's geometry; refreshed after any location correction (see "Coordinate corrections and lineage") |
| `Altitude_m` | Float, meters | ✅ | — | |
| `GPS_Accuracy_m` | Float, meters | ✅ | — | **See "Resolved conflict #2" below** |
| `Perpendicular_Height_m`, `Inclination_deg`, `Inclined_Height_m` | Float | ✅ | ⚠️ Field_Guide only had flat `Height_m` *(resolved)* | SCHEMA.md's consolidated-adjusted model is more precise and reflects actual live protocols -- `Field_Guide_Reference.md`'s simpler version is retired.[^1] |
| `Crown_Width_m`, `Crown_Base_Height_m` | Float, meters | ✅ | — | |
| `Date`, `Time` | Date / Text | ✅ | — | `SCHEMA.md` standard: `YYYY-MM-DD` and 24-hour `HH:MM`. A spreadsheet export may mix formats (text dates, Excel serial numbers, 12-hour times); standardize on import. |
| `Notes` | Text | ✅ | — | Currently also carries surveyor name and structured comments as free text. Left out of public-facing datasets for privacy (`SCHEMA.md` Data Governance Rules). |
| `Photo` | Text (path/URL) | ✅ (as `Photo`) | ⚠️ named `Photo_URL` *(resolved)* | Both the legacy sheet and SCHEMA.md use `Photo` -- resolved 2026-07-20, keeping `Photo` |

## Fields defined in the schema but NOT yet populated

| Field | Defined in | Status |
|---|---|---|
| `Status` | `SCHEMA.md` (marked **Required**) | The column exists in the mastersheet header, but its values are blank. This is the most substantial gap between the schema-as-written and the schema-as-lived. It is populated by the validation checks in `protocols/point_validation_SOP.md` and by field confirmation. (The ArcPy script that was written to populate it, `point_validation_toolkit.py`, was discontinued in Dec 2026 and removed from the repo. It remains in git history, and a future project may restore it at its own discretion; see `protocols/point_validation_SOP.md`, Appendix A. The checks are run with ArcGIS Pro's own tools.) As of SCHEMA.md v2 (2026-07-20), the domain includes `Duplicate_Candidate` (see "Schema addition -- adopted" below). |
| `Surveyor_Name` | `SCHEMA.md` | The column exists but is blank. The name is still embedded as the first line of the free-text `Notes`/comment field per the in-field collection protocol (e.g., "Team A, LEAD"). Worth eventually splitting into its own field, but that's a later cleanup, not urgent. Left out of public-facing datasets for privacy. |
| `Collection_Method` | `SCHEMA.md` | Column added to the mastersheet (2026-09); values are blank for legacy points. Added to support Objective 1 (GPS Accuracy Testing) by recording which device (`Smartphone_GNSS` vs `Garmin_GPSMAP_65s`) captured each point -- without it, phone-vs-Garmin accuracy comparison isn't possible. Not required, since it can't be captured retroactively for older points. As of SCHEMA.md v3, the domain also includes `Imagery_Corrected`. The Garmin hardware workflow is discontinued for this cohort (`PROJECT_STATUS.md`); the value stays in the domain for a future cohort. |
| `Orig_Latitude`, `Orig_Longitude` | `SCHEMA.md` v3 (2026-12-17) | Not present yet. Created in the feature class at the first location correction; hold the coordinates as originally captured. |
| `Coord_Edit_Date` | `SCHEMA.md` v3 (2026-12-17) | Not present yet. Created at the first location correction. |

## Fields that existed only in `Field_Guide_Reference.md` (retired)

`Genus`, `Condition_Notes`, `Xcoord`/`Ycoord`, `Last_Verified` existed only in the older reference doc and were never carried into the live schema. **RESOLVED 2026-07-20:** `Field_Guide_Reference.md` has been formally retired (kept in the repo only as a deprecated historical record with its own deprecation notice) since the live data already tracked `SCHEMA.md` almost exactly and these four fields were never adopted.

## Resolved conflict #1 — DBH units

`Field_Guide_Reference.md` said `DBH_in` was measured in **centimeters**, contradicting its own field name (`_in` = inches) and contradicting `SCHEMA.md`. The field data collection protocol settles it directly: volunteers are instructed to measure trunk diameter and enter it in **inches**. **`SCHEMA.md` was correct -- the live mastersheet already used inches, so no data changed.** `Field_Guide_Reference.md` has been retired (2026-07-20) with this units error documented in its deprecation notice, rather than left to confuse a future reader.

## Resolved conflict #2 — GPS accuracy has three different numbers, and that's actually fine

Across the documents, "accuracy" appears as ±2 m (project proposal's overall target), ±1–3 m (equipment description), a ≤3 m / 3–5 m / >5 m tier (`SCHEMA.md`), and ≤5 m preferred / retake above 10 m (field collection cheat sheet). Separate what each one is measuring to avoid contradictions:

| Tier | Value | Purpose |
|---|---|---|
| **Collection-time floor** | Retake if reading is worse than ~5 m (10 m hard-stop) | What a volunteer accepts *in the moment*, per the GPS Best Practices Cheat Sheet[^2] |
| **Dataset classification** | ≤3 m Verified · 3–5 m Conditional · >5 m Needs correction | How `GPS_Accuracy_m` is interpreted *after* collection, per `SCHEMA.md`[^3] |
| **Project-level goal** | ±2 m | The aggregate accuracy target for the finished, defensible dataset, per the project proposal's Measurable Outcomes |

This table itself fixes and ensures a concrete GPS accuracy scale.

## Resolved conflict #3 — Tree_ID format

`SCHEMA.md`'s original Format Examples (`000123`, `2022-045`) didn't match the real mastersheet. The live data uses two parallel formats: a 4-digit zero-padded number for tagged trees (`0001`) and a `UT-` prefix + 3-digit zero-padded number for untagged trees (`UT-001`). Both examples in `SCHEMA.md` have been corrected to match the project's set standard. Because both depend on leading zeros, `Tree_ID` must always be handled as text, never as a number -- a plain numeric read (default CSV import in Excel or most scripting tools) silently drops the leading zeros and corrupts the ID.

**Observed 2026-12-17:** a CSV export of the mastersheet had already lost the padding on tagged trees (IDs appeared as `1`, `289`), while one stray row still showed `0289`. Rule (now in `SCHEMA.md` v3): re-pad purely numeric tagged IDs to four digits as text before any comparison or load. Check for this on every import.

## Schema addition -- adopted

`Status`'s original allowed values (`Existing`, `Needs_Verification`, `Missing_Tag`, `New_2025`, `Uncertain_Location`, `Removed`) had no value for **exact or near-duplicate coordinate records** -- a real, distinct QA case (instance of the same tree logged twice) that isn't the same as `Removed` (physically confirmed gone). This document originally recommended adding one; **as of SCHEMA.md v2 (2026-07-20), it's adopted:**

- **`Duplicate_Candidate`** -- flagged by automated QA as a likely duplicate location and/or duplicate `Tag_ID` (excluding `"None"`); requires human review before deletion, never auto-removed. It was first set by the ArcPy script `point_validation_toolkit.py` (discontinued Dec 2026, removed from the repo, recoverable from git history; see `protocols/point_validation_SOP.md`, Appendix A); it is now set by the automated duplicate check in ArcGIS Pro (Find Identical).

## One naming inconsistency -- resolved

`SCHEMA.md` used `New_2025` as a `Status` value; `Field_Guide_Reference.md` used `New_Tree2025`. **Resolved 2026-07-20:** `SCHEMA.md`'s `New_2025` stands, since that document is authoritative -- and since `Field_Guide_Reference.md` is now retired, there's no longer a second version in circulation to conflict with it.

**Scope clarified 2026-12-17 (SCHEMA.md v3):** `New_2025` is a fixed label meaning "added after the 2022 baseline," whatever year the tree was added. The `Date` field records when.

## Coordinate corrections and lineage

When a point's location is corrected after field or remote verification, the edit is made on the WGS 84 feature class (procedure: `gis/arcgis_pro_workflow.md` Section 4). Moving a point changes only its geometry, so the coordinate columns must be refreshed and the original values preserved.

| Field | Role after a correction |
|---|---|
| `Latitude` / `Longitude` | Current coordinates. Always equal to the geometry; refreshed after every edit. |
| `Orig_Latitude` / `Orig_Longitude` | Coordinates as originally captured. Filled the first time a point is corrected; never overwritten afterwards. |
| `Coord_Edit_Date` | Date of the most recent correction. |
| `Collection_Method` | Device or method that produced the current coordinates (for example, `Garmin_GPSMAP_65s` for a re-measure, or `Imagery_Corrected`). |
| `GPS_Accuracy_m` | Accuracy of the reading that produced the current coordinates when device-based. What an imagery-corrected point carries is an open item (`SCHEMA.md`), so an old poor reading doesn't re-flag a corrected point. |

## Automated desk-based QA's advantages and disadvantages

A desk-based check against existing coordinates can flag *possible* issues (poor recorded accuracy, duplicate locations, missing attributes) but **cannot** confirm field-truth states like `Missing_Tag`, which specifically means a crew physically found the tree but not its tag, a discrepancy which only in-situ validation can establish. The checks leave `Status` alone in that case rather than asserting something they can't know, and just note the gap.

## Coordinate system note

Per `SCHEMA.md` and the project proposal: primary storage is WGS 84 (EPSG:4326) decimal degrees, but analysis must happen in the working projection, **UTM Zone 11N (WGS 84)**. Distance-based checks (the duplicate tolerance in Find Identical, boundary and plausibility checks) must run on the UTM 11N working copy, not the raw lat/long storage layer; a tolerance in meters is meaningless against unprojected degrees and will silently misbehave.

The UTM copy is generated from the WGS 84 feature class with the `Project` tool and is never edited by hand. Coordinate corrections are made on the WGS 84 feature class, and `Project` is re-run afterwards (`gis/arcgis_pro_workflow.md` Sections 3 and 4).

## Photo field name -- resolved

The only discrepancy was `Photo` (`SCHEMA.md`, live sheet) vs. `Photo_URL` (`Field_Guide_Reference.md`) -- a naming difference only, no underlying data change. **Resolved 2026-07-20:** the field stays `Photo`, matching both `SCHEMA.md` and the live mastersheet; `Field_Guide_Reference.md`'s `Photo_URL` naming is retired along with the rest of that document.

## Footnotes

[^1]: SCHEMA.md was created after the first two in-situ community data collection days (Dec. 2025 & April 2026), which is why its lean-adjusted height model postdates and supersedes Field_Guide_Reference.md's simpler flat-height field.

[^2]: Open item -- confirm the ~5 m / 10 m hard-stop is actually being followed in-situ during collection days, not just written down.

[^3]: The 3–5 m / >5 m thresholds may prove too conservative once GPS Accuracy Testing (Objective 1) produces real device-comparison numbers, particularly given early indications on Garmin GPSMAP 65s accuracy -- revisit after that testing, not prior.
