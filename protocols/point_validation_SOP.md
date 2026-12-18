# GPS Accuracy Testing & Point Validation Methodology
**Tree Inventory GIS Project -- Objective 1 & 2 support**

## 1. Purpose

Every point currently in the GIS ends up in one of two states: **classified with a `Status` value already in the schema**, or genuinely unresolvable at a desk and passed to the field-verification queue. This document defines exactly how that classification happens, using the project's own existing `Status` field domain rather than inventing a parallel one, which may lead to problems down the line.

## 2. Why this matters beyond internal QA

A tree inventory feeding into climate action, canopy analysis, or grant reporting is only as credible as its underlying spatial and attribute accuracy. This validation pass is what makes the dataset defensible when someone asks "how do you know these points are accurate?" -- and it directly produces the "Data Integration & Quality" outcome in the project proposal.

## 3. The `Status` field (already defined in `SCHEMA.md`, not yet populated in the mastersheet)

| Value | Meaning | Set by this process when... |
|---|---|---|
| `Existing` | Verified in field, matches ID and tag | Field crew confirms -- not something a desk check can assert |
| `Needs_Verification` | Default for legacy data not yet field-checked | Default state; also assigned when required attributes are missing |
| `Missing_Tag` | Tag missing/damaged/illegible | **Field-confirmed only** -- see Section 6 |
| `New_2025` | Newly added tree (fixed label for every tree added after the 2022 baseline) | Set at time of new-tree entry, not by this validation pass |
| `Uncertain_Location` | GPS error >3–5 m, unclear placement, or implausible position | Assigned by the checks below |
| `Removed` | Tree no longer present | Field-confirmed only |
| `Duplicate_Candidate` *adopted (SCHEMA.md v2)* | Likely duplicate coordinate record | Assigned by the duplicate check below; never auto-deleted |

## 4. Validation checks, in priority order

Run against the **UTM Zone 11N projected** feature class (not raw WGS 84 lat/long -- see coordinate system note in the data dictionary).

*These six checks run with ArcGIS Pro tools (Check Geometry, Find Identical, Select By Attributes, Select Layer By Location, Calculate Field). Step-by-step tool recipes will be added to `gis/arcgis_pro_workflow.md` after the first live run.*

### Check 1 — Geometry validity
Null/empty geometry, or coordinates outside the campus extent. → `Needs_Verification`, note "no geometry captured."

### Check 2 — Duplicate / near-duplicate location
Two or more points within a set tolerance (start at 1 m, revise once GPS Accuracy Testing produces real device-comparison numbers). → `Duplicate_Candidate`, flagged for human review -- never auto-removed, since a true duplicate (same tree logged twice) looks identical at this stage to two legitimately close trees.

### Check 3 — Positional plausibility
Point falls outside the expected campus boundary, or (if building footprint layers are available) inside a building or roadway. → `Uncertain_Location`, note the specific reason.

### Check 4 — Recorded GPS accuracy
Using the schema's own tiering: `GPS_Accuracy_m` ≤3 m passes untouched; 3–5 m → `Uncertain_Location` ("conditional accuracy, recommend recheck"); >5 m → `Uncertain_Location` ("exceeds even the field collection floor, needs remeasurement").

*Open item (decide in the live run):* a point whose location was corrected after verification (`Collection_Method` = `Imagery_Corrected`, or a field re-measure) should be judged on the accuracy of its *current* coordinates, not its original reading. Otherwise the old poor `GPS_Accuracy_m` value would re-flag a corrected point. See `SCHEMA.md` (`GPS_Accuracy_m`).

### Check 5 — Required attribute completeness
Missing `Species`, `DBH_in`, or `Condition`. → `Needs_Verification`, note which field is missing.

### Check 6 — Tag_ID blank
This is **not** the same as `Missing_Tag` (see Section 6). A blank `Tag_ID` is filled with `"None"` on import (`SCHEMA.md`), and `"None"` is not `Missing_Tag`. It is noted -- it does not change `Status` on its own, since a desk check can't tell "field never checked" apart from "tag confirmed absent." Duplicate-`Tag_ID` checks ignore `"None"`.

## 5. Remote verification protocol (Google Earth)

A point flagged `Uncertain_Location` can be resolved without a field visit only if: the tree is visible and identifiable in current imagery, its canopy clearly corresponds to one distinct tree, and there's no ambiguity about which tree the record refers to. If any of those fail, it goes to the field queue instead of being guessed at. Log the imagery source and date used, in `Notes`, for defensibility.

## 6. What automated desk-based QA cannot determine

`Missing_Tag` and `Removed` are field-truth states -- they mean a crew physically checked and found a specific condition. A desk-based check has no way to confirm either, so it never sets these values. A blank `Tag_ID` in the data is left as `Needs_Verification` (or whatever it already was) with a note, not silently upgraded to a claim the automation can't back up.

## 7. Weekly workflow

1. Run the Section 4 checks with ArcGIS Pro tools.
2. Review summary counts by `Status`
3. Export everything not `Existing`/passing to a working table -- this is both the remote-verification queue and the field re-log punch list
4. Work remote verification first, then hand the remainder to the field crew
5. Track weekly: % of inventory with a `Status` value assigned -- not % `Existing`, since that's a later target as remeasurement happens

## 8. Standards this approach draws on
See `docs/REFERENCES.md` for full citations and what each source informed.

- **Metadata structure** (positional accuracy, attribute accuracy, lineage/date) mirrors the core building blocks of ISO 19115 / FGDC CSDGM
- **Accuracy reporting** — once GPS Accuracy Testing has real device-comparison numbers, consider stating dataset-wide accuracy in the NSSDA style (accuracy at a stated confidence level) alongside the project's ±2 m target, rather than a bare meters figure

---

## Appendix A — Archived automation script (`point_validation_toolkit.py`)

**Status:** Discontinued in Dec 2026 due to project time constraints. Removed from the working tree; preserved in git history. A future project may restore and adapt it at its own discretion. It was never run against real data (tested only on a 2-row sample outside ArcGIS Pro).

**What it did:** an ArcPy script for ArcGIS Pro that ran the Section 4 checks and wrote `Status` and `Notes`. The supported route is now the same checks run with ArcGIS Pro's own tools (`gis/arcgis_pro_workflow.md`).

**Fix before reuse (found by reading, not running):**
1. It treats the `Tag_ID` placeholder `"None"` as a real tag, which would mass-flag false `Duplicate_Candidate` records.
2. It can overwrite field-confirmed `Status` values (`Existing`, `Removed`, and so on).
3. It appends its `Notes` text again on every run.
4. It writes `Status` onto the UTM working copy, which is regenerated from the WGS 84 feature class (results would be lost or need copying back).
5. A corrected point can be re-flagged by its old `GPS_Accuracy_m` value (see the open item under Check 4).

**How to recover it:** on GitHub, open the repository's Commits page for `scripts/point_validation_toolkit.py`. Open the commit just before the deletion, click the `<>` icon ("Browse the repository at this point in the history"), then open `scripts/`. Always test on a copy of the data first.
