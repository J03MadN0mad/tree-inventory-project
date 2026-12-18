# Data Integration Checklist

**Campus Tree Inventory GIS Project**

## Purpose

Use this checklist whenever a new field collection is incorporated into the authoritative dataset. Every incoming record must be matched, reconciled (comparing an incoming record against the existing records in the authoritative feature class), flagged for verification, or intentionally excluded before it is loaded into that feature class -- nothing gets in unaccounted for.

This is the practical step-by-step companion to [`gis/database_development_workflow.md`](./database_development_workflow.md)'s Section 2 (Data Staging), Section 3 (Data Reconciliation), and Section 5 (Integration into GIS) -- that document explains the *why* of the pipeline; this one (`data_integration_checklist.md`) is what you actually check off while doing it.

**Terms used in this checklist** (workspace: `C:\GIS\TreeInventory\`; see `gis/arcgis_pro_workflow.md` Section 0)

| Term | Meaning | Where it lives |
|---|---|---|
| **Historical** | Raw archive of each field-day export, exactly as received | `01_raw` (read-only) |
| **Working** | Active cleaning, comparison, and reconciliation | `02_clean` |
| **Reconciled table** | The Working table once Sections 1-11 are complete, ready to load (the "Master tier" in `database_development_workflow.md` Section 2) | `02_clean` |
| **Master GIS** | The authoritative WGS 84 feature class, the single source of truth | `03_gis\TreeInventory.gdb` (`TreePoints_WGS84`; final name set in Step 2 of the live workflow) |
| **Export** | A dated snapshot generated *from* Master GIS; never edited | `04_exports` |

> **Core rule:** Do not delete questionable records simply because they conflict. Preserve the evidence in Historical or Working (preferably both; Historical if you are having trouble choosing), and only place the resolved record in Master GIS.

---

## 1. Prepare the Incoming Data

**Before comparison:**

- [ ] Preserve the original field-day export in Historical (`01_raw`)
- [ ] Copy the new records into Working (`02_clean`)
- [ ] Match the Master GIS field names exactly
- [ ] Keep `Tree_ID` and `Tag_ID` as **text**, never numbers (Excel strips or adds leading zeros and breaks IDs like `UT-001`)
- [ ] Confirm Tree_ID matches the SCHEMA.md format (tagged 0001, untagged UT-001). A spreadsheet export may have stripped the zeros (1, 289): re-pad as text first (data-dictionary.md, Resolved conflict #3).
- [ ] Confirm `Tag_ID` formatting
- [ ] Confirm latitude/longitude are numeric
- [ ] Confirm DBH and measurement fields contain numbers only
- [ ] Confirm dates/times are valid
- [ ] Do not load anything into the Master GIS feature class yet

---

## 2. Check for Duplicate Tree_IDs

Sort `Tree_ID` smallest to largest. Look for any ID appearing more than once, or unexpected formatting differences between rows that should match.

**Excel helper** (if `Tree_ID` is in column A):
```
=COUNTIF($A:$A,A2)
```

| Result | Meaning |
|---|---|
| 1 | `Tree_ID` occurs once |
| 2+ | `Tree_ID` requires review |

**Important:** a repeated `Tree_ID` is not automatically a duplicate -- continue to Step 3 before concluding anything.

---

## 3. Compare Tag_ID

<details>
<summary><strong>Why both Tag_ID and Tree_ID get checked, not just one</strong></summary>

`Tag_ID` identifies the physical tree (the tag on the trunk); `Tree_ID` is the project's persistent record identity. The two can disagree: one tag number can appear under two different `Tree_ID`s (Case B below), or one `Tree_ID` can be logged twice (Case A below). Checking only one of them would miss one of those failures.

</details>

`Tag_ID` is the primary field-level reference for determining whether two records **may** represent the same physical tree -- a starting signal, not a final answer.

**Excel helper** (if `Tag_ID` is in column B):
```
=COUNTIF($B:$B,B2)
```
Flag any result greater than 1.(ignore Tag_ID = "None")

---

## 4. Apply the Duplicate/Conflict Logic

**Case A — Same `Tree_ID` + Same `Tag_ID`**
Two records with identical or essentially identical information.

- [ ] Confirm records represent the same tree
- [ ] Keep the appropriate authoritative record
- [ ] Preserve the original record in Historical
- [ ] Remove the redundant record from the Working copy
- [ ] Do not create two GIS points

*Classification: Duplicate survey record.*

**Case B — Same `Tag_ID` + Different `Tree_ID`**
The trickier case -- the same physical tag showing up under two different database identities.

- [ ] Compare species
- [ ] Compare coordinates
- [ ] Compare photographs
- [ ] Compare dates
- [ ] Compare field notes
- [ ] Determine whether the records could represent the same physical tree
- [ ] If unresolved → `Needs_Verification`, flag for in-situ field validation

**Never resolve a species conflict by guessing.**

<details>
<summary><strong>How this relates to the automated `Duplicate_Candidate` status</strong></summary>

Case A above and the `Duplicate_Candidate` status (`SCHEMA.md`) are two different mechanisms, not competing ones. Case A is a **manual, confirmed** duplicate a human has already resolved during reconciliation -- by the time it's handled here, it's cleaned up directly, no `Status` flag needed going forward. `Duplicate_Candidate` is for the **automated, tentative** case -- the automated duplicate check in ArcGIS Pro (Find Identical) flagging two points that are merely *close enough* to maybe be the same tree, without a human having confirmed anything yet. One is "we know, it's fixed." The other is "we're not sure, go check."

</details>

---

## 5. Check Species Conflicts

If the same `Tag_ID` has different species recorded:

- [ ] Do **not** automatically overwrite either species
- [ ] Mark `Needs_Verification`
- [ ] Add a note describing the conflict
- [ ] Add the tree to the field-validation list

*Example note format: "Tag_ID 1 -- Tree_ID 0001."*

---

## 6. Check Coordinate Conflicts

For preliminary Excel screening, flag records where coordinates differ substantially, the point falls outside the expected campus area, the point falls in a building/road/impossible location, or `GPS_Accuracy_m` is high. Use GIS for the final spatial comparison once you have both records' coordinates.

**GPS status logic** *(same tiers as `SCHEMA.md` -- kept here at-a-glance for active reconciliation work, not a second independent definition of them)*:

| GPS Accuracy | Working Classification |
|---|---|
| ≤3 m | Spatially verified/acceptable |
| >3–5 m | Conditional / review |
| >5 m | Uncertain location |

These thresholds are project acceptance criteria, not a claim that the GPS measurement itself has centimeter-level accuracy.

---

## 7. Identify New Trees

If a `Tag_ID` does not exist in the Master GIS feature class:

- [ ] Confirm it is genuinely a new tree
- [ ] Assign appropriate `Tree_ID`
- [ ] Assign New_2025 (fixed label for every tree added after the 2022 baseline; the Date field records when; see SCHEMA.md)
- [ ] Check coordinates
- [ ] Check species
- [ ] Check for accidental duplicate tags

---

## 8. Identify Missing/Removed Trees

If a previously inventoried tree is not found during a new field collection, **do not automatically delete it.**

- [ ] Confirm the survey team actually covered the location
- [ ] Check imagery
- [ ] Check field notes
- [ ] Check whether the tree was removed
- [ ] If confirmed absent → `Removed`
- [ ] If uncertain → `Needs_Verification`

`Removed` is a field-confirmed state only — see `protocols/point_validation_SOP.md` Section 6 for why a desk check alone can never assign it.

---

## 9. Apply Status

Every record should have a status that tells the next person what needs to happen next -- status should drive the next action, not just describe the record.

| Status | Action |
|---|---|
| `Existing` | Verified tree |
| `Needs_Verification` | Identity/existence requires field review |
| `Missing_Tag` | Tree exists but tag requires attention |
| `New_2025` | Newly identified tree |
| `Uncertain_Location` | Spatial position requires correction |
| `Removed` | Confirmed no longer present |
| `Duplicate_Candidate` | Automated flag from the ArcGIS Pro duplicate check (Find Identical) -- human review required, never auto-deleted (not typically assigned during this manual checklist -- see Section 4's note above) |

---

## 10. Check for Empty / Invalid Values

Before GIS import:

- [ ] No blank `Tree_ID` for known trees
- [ ] No duplicate authoritative `Tree_ID`
- [ ] Tag_ID checked (ignore "None").
- [ ] Species standardized
- [ ] DBH numeric
- [ ] Latitude numeric
- [ ] Longitude numeric
- [ ] GPS accuracy numeric
- [ ] Dates valid
- [ ] No accidental text in numeric fields

**Useful Excel tests** -- numeric field check: `=IF(ISNUMBER(G2),"OK","CHECK")` · blank detection: `=IF(G2="","MISSING","OK")` (swap `G2` for the relevant cell).

---

## 11. Final Working-Sheet QA

Before loading records into Master GIS:

- [ ] Duplicate `Tree_ID` review complete
- [ ] Duplicate `Tag_ID` review complete
- [ ] Species conflicts identified
- [ ] Coordinate conflicts identified
- [ ] New trees identified
- [ ] Removed trees investigated
- [ ] Status assigned
- [ ] GPS accuracy reviewed
- [ ] Required attributes checked
- [ ] No unresolved duplicates accidentally entered into Master GIS

---

## 12. Update Master GIS

**Only after reconciliation, Master GIS should contain: one authoritative record per physical tree, correct `Tree_ID`, correct `Tag_ID` where known, best available coordinates, current attributes, appropriate `Status`, and documentation of any unresolved uncertainty.**

Load procedure: `gis/database_development_workflow.md` Section 5.

**Do not:** delete historical evidence · guess conflicting species · move questionable GPS points without documentation · treat high-accuracy claims as field verification · overwrite the authoritative GIS layer without preserving the previous version (back up first: `gis/arcgis_pro_workflow.md` Section 4, rule 2).

---

## 13. ArcGIS Pro Validation

After updating the Master GIS feature class -- this overlaps with `gis/arcgis_pro_workflow.md` Section 11 (Quality Control); same checks, this is the moment in the pipeline they actually happen:

- [ ] Open the updated feature class in ArcGIS Pro
- [ ] Re-run `Project` to refresh the UTM working copy (`gis/arcgis_pro_workflow.md` Section 3)
- [ ] Confirm all expected points appear
- [ ] Check for points outside the campus boundary
- [ ] Check obvious spatial outliers
- [ ] Symbolize by `Status`
- [ ] Compare against aerial imagery
- [ ] Review high-uncertainty areas
- [ ] Confirm the number of GIS records matches the reconciled table

---

## 14. Final Reconciliation Record

Before declaring the update complete, record:

```
Field Collection Date:
Source File:
Records Received:
Records Added:
Records Matched:
Duplicates Removed:
Conflicts Flagged:
Trees Marked Uncertain_Location:
Trees Marked Removed:
Coordinate Corrections Applied:
GIS Records After Update:
Export Created (filename):
Date Integrated:
Reviewed By:
```

This is the audit trail nothing else in this repo currently produces, and it serves as evidence `point_validation_SOP.md`'s stated purpose (*"defensible when someone asks 'how do you know these points are accurate?'"*) depends on. Worth keeping one of these per field collection, maybe archived alongside the corresponding Historical-tier export.

---

## Decision Tree

```mermaid
flowchart TD
    A[New Record] --> B{Does Tag_ID already exist?}
    B -->|No| C[New tree → Check → Add to Master]
    B -->|Yes| D{Does it represent the same physical tree?}
    D -->|Yes| E[Compare attributes]
    E --> F{Same Tree_ID?}
    F -->|Yes| G[Duplicate / update record]
    D -->|Uncertain| H[Needs_Verification]
    H --> I[Field validation]
```

## Golden Rules

- `Tag_ID` helps identify the physical tree; `Tree_ID` provides the project's persistent record identity.
- Same `Tag_ID` + different species = investigate, never guess.
- Same `Tree_ID` + same `Tag_ID` + identical survey = duplicate candidate.
- A missing tree is not automatically a `Removed` tree.
- Poor GPS does not mean the tree is wrong; it means the location needs review.
- Preserve raw evidence; clean the working dataset; maintain one authoritative GIS record.
- Every unresolved problem should have a `Status` that tells the next person what to do.
- GIS validation is the final spatial QA/QC step before the dataset is treated as authoritative.

## Recommended File Flow

```mermaid
flowchart TD
    A[Raw Field Export] --> B["01_raw<br/>(unchanged archive)"]
    B --> C["02_clean<br/>(clean + compare + reconcile)"]
    C --> D["ArcGIS Pro Feature Class<br/>(authoritative)"]
    D --> E["Web Map / Analysis / Reporting"]
    D --> F["04_exports<br/>tree_inventory_YYYY-MM-DD.csv"]
    F --> G["data/exports/<br/>(public tier, after review)"]
```