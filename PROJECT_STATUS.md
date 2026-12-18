# Project Status

Last updated: 2026-12-17

**NOTE TO FELLOW OR PROJECT LEAD** This living document exists as an up-to-date status page of the project's 8 Objectives. It is our goal for this repository to never overstate where the project actually is, for the purpose of transparency and repeatability. We plan to update it as work happens.

**Below are the current 8 Objectives for our project and what they aim to achieve:**

| # | Objective | Status | Notes |
|---|---|---|---|
| 1 | GPS Accuracy Testing & Integration | 🟡 In progress | Validation methodology (`protocols/point_validation_SOP.md`) built and matched to the schema in `docs/SCHEMA.md`. A tentative ArcPy script was written to automate it, but that workflow is **⚫ discontinued (Dec 2026, project time constraints)**. The script was removed from the repo; it remains in git history, and a future project can restore it (`protocols/point_validation_SOP.md`, Appendix A). The SOP's checks are to be run with ArcGIS Pro's own tools instead (Check Geometry, Find Identical, Select By Attributes, Calculate Field). The Garmin GPSMAP 65s hardware workflow is **⚫ discontinued** for this cohort (still documented in `protocols/gps_best_practices_cheat_sheet.md` Section 6 for a future cohort). *First live run against the real inventory not yet completed.* |
| 2 | Spatial Accuracy Finalization | ⚪ Not started | Depends on results of Objective 1's first run. |
| 3 | Field Data Collection Optimization | 🟡 In progress | Existing in-field protocol formalized into `protocols/field_data_collection_protocol.md`. Field-tested once informally; not yet run against the standardized version in this repo. |
| 4 | GIS Protocol Standardization | 🟡 In progress | Finalizing the ArcGIS Pro mapping workflow (`gis/arcgis_pro_workflow.md`), which is public-facing within this repo as the instructional how-to (the separate Google Doc runbook plan was dropped in Dec 2026). Reconciled three previously conflicting schema sources into `docs/data-dictionary.md` -- isolated and resolved a DBH unit error, a three-way GPS accuracy inconsistency, a naming drift, and a Tree_ID format mismatch. **Dec 2026:** declared the WGS 84 feature class the single authoritative dataset (the mastersheet is a dated export), published `docs/SCHEMA.md` v3, and drafted workspace setup and coordinate-correction procedures from Esri documentation. *The live test of the full workflow in ArcGIS Pro 3.7 has not been run yet.* |
| 5 | Web Map & Visualization Stability | ⚫ Discontinued | Dropped in Dec 2026 due to project time constraints; no documented output. `gis/arcgis_pro_workflow.md` Section 8 is held for a future cohort. |
| 6 | Multi-Stakeholder Integration | ⚫ Discontinued | Dropped in Dec 2026 due to project time constraints, including the planned Facilities editing access. |
| 7 | Mentorship & Shadowing Program (Fall Launch) | ⚫ Discontinued | Dropped in Dec 2026 due to project time constraints. (Earlier note: feasibility for the Fall was still to be determined.) |
| 8 | Documentation & Knowledge Repository | 🟡 In progress | This repository is that objective. It is public and still being built. |

**Legend:** ⚪ Not started · 🟡 In progress · 🟢 Complete · ⚫ Discontinued (dropped for this cohort due to project time constraints, Dec 2026; the documentation stays so a future cohort can pick it up)

## Current Blockers

**|| RESOLVED 2026-07 || License extension granted; ArcGIS Pro 3.7 access is working.** The full run against real production data is still queued. It needs the real mastersheet **with coordinates** (the sample used for cleaning tests had coordinates intentionally removed). No estimated date of implementation yet.

## Data quality issues found during sample testing (conducting check)

|| **Final review needed as of 2026-10-9**

- Tree_ID 2: Species "Quercia macrocarpa" -- likely typo for Quercus macrocarpa (bur oak)
- **RESOLVED 2026-09-26** Trailing whitespace present on some Species/Condition values. Worth a trim pass before final QA

**Found in a 416-row sample export, 2026-12-17** *(coordinates intentionally blank; the real file has not been cleaned yet)*:

- 48 completely empty rows and 2 unnamed empty columns; file saved as Latin-1 instead of UTF-8
- Tagged `Tree_ID`s had lost their zero-padding (`1` instead of `0001`); fixed by re-padding as text on import (`docs/SCHEMA.md` v3)
- 16 dates stored as Excel serial numbers; other dates and times mixed text formats and 12/24-hour clocks
- About 50 distinct `Species` values (102 records) are typos, capitalization variants, genus-only entries, or synonyms needing a decision
- `Condition` blank on 352 of 368 records; one non-domain value ("Healthy")
- Implausible numbers to send to the field queue: 5 inclinations beyond ±90°, 6 inclined heights over 40 m, 11 crown widths over 40 m, 1 DBH over 100 in
- `GPS_Accuracy_m`: of 346 records with a reading, only 6 are ≤3 m and 176 are over 5 m

## Access tiers (as currently planned)

- **Public GitHub repo** -- Documented transcript of the project, to be used as a reference by any community college wanting to replicate this workflow.
- **Public web map** -- graphical point display, read-only *(Objective 5, ⚫ discontinued for this cohort)*
- **Datasheet + raw GIS resources** (.shp, geodatabase, .tiff) -- fully public, extractable, once the inventory is validated. The public datasheet is a dated export (`tree_inventory_YYYY-MM-DD.csv`) generated from the authoritative feature class, without the `Notes` and `Surveyor_Name` fields. The same two fields are removed from the public shapefile and geodatabase copies. Deliberately open to any community college wanting to replicate this workflow, not gated to internal academics only.
- **Facilities** -- needs elevated access to the web map for active management (likely edit-level, not just viewing). Specifics pending the department's ESRI licensing decision -- *(⚫ discontinued: Objective 6, project time constraint)*

## What's tangible at this time

- A triage methodology (`protocols/point_validation_SOP.md`) that populates the project's own existing `Status` field, matched against the actual schema. An ArcPy script automating it was written but discontinued in Dec 2026 and removed from the repo; it remains in git history (`protocols/point_validation_SOP.md`, Appendix A).
- A reconciled data dictionary that resolved four concrete discrepancies across the project's three schema documents (see `docs/data-dictionary.md`), and an authoritative schema (`docs/SCHEMA.md` v3)
- The full in-field data collection protocol and GPS best practices cheat sheet, formalized from existing working documents, including a Garmin GPSMAP 65s GNSS hardware workflow *(⚫ Garmin workflow discontinued for this cohort due to project time constraints)*
- A documented ArcGIS Pro workspace setup, data-flow rules (raw → clean → feature class → export), and a coordinate-correction procedure in `gis/arcgis_pro_workflow.md`, with an updated reconciliation checklist in `gis/data_integration_checklist.md` *(drafted; not yet run end to end)*
- A documentation practice split across the project team's internal documentation and this public repo, with a defined rule for when something graduates from draft to public record
- The schema addition `Duplicate_Candidate` is a formally approved change to the schema. It was first set by the discontinued ArcPy script; it is now set by the ArcGIS Pro duplicate check (Find Identical).

## What hasn't been implemented yet

- No live validation run has been executed against the actual inventory dataset. The ArcPy script was written and matched to the real schema but never run against real rows *(Python workflow discontinued due to project time constraint)*. Validation will use ArcGIS Pro's native tools in the live test.
- The coordinate-correction procedure (`gis/arcgis_pro_workflow.md` Section 4) is drafted from Esri documentation but has not been run on project data.
- Objectives 5, 6, 7 are ⚫ discontinued and have no documented output in this repo.
- The field collection protocol has been tested on multiple occasions, informally & formally, prior to this repo's existence; *(not yet re-validated against the version written here; re-validation dropped due to project time constraints)*
- **|| RESOLVED 2026-09 ||** `Collection_Method` is defined in the schema and the column has been added to the mastersheet; values are blank for legacy points.

## What I'd (the original project manager) do differently

**Lessons from the Validation phase:**

- The three-way schema drift (SCHEMA.md, Field_Guide_Reference.md, and the live sheet quietly disagreeing with each other) happened because nothing was validating new reference documents against the ones already in use. Next time, any new protocol or reference doc gets checked against the existing ones *before* it's adopted, not reconciled after the fact.
- Terminology drifts the same way schemas do. "Master dataset" meant the Excel sheet in some documents and the GIS layer in others. Name the one authoritative dataset early (here, the feature class) and define every other copy (raw archive, cleaned table, dated export) by its relationship to it.
- **origin of diligence reporting in relation to LLM usage within this project**: With a limited, defined number of authorized work hours as a fellow, the highest-leverage split wasn't "AI vs. me", it was mechanical work vs. judgment calls. Delegating fast, well-defined tasks (reconciling documents, drafting and troubleshooting of established scripts, formatting done within isolated draft documents (i.e. docs), and vetting reference literature) freed my actual hours for the prioritized tasks that needed a person: deciding which schema value wins when two documents disagree, judging (based on my GIS/forestry experience and the context of this project) whether a protocol is field-ready, deciding what's valid/relevant enough to publish. Criteria that must be reviewed and finalized by the fellow/project team.
- The real fix (based on research of similar projects) for schema drift is an *automated validation step between Arboreal exports and the MASTERDATASHEET that checks incoming data against one canonical schema before it's merged in*, so a fourth conflicting version can't quietly form the same way the first three did during the project pilot year.

**Priorities before the next community data collection day (anticipated 2026-12) or your first collection day (if you are replicating this project at your home institution):**

- Technology limitations need to be addressed *before* a collection day, not discovered during one -- specifically, confirming GPS accuracy expectations (phone vs. Garmin, when to use which, if a future cohort adopts the Garmin track) are understood by every volunteer lead beforehand, not troubleshot tree-by-tree in the field -- which may introduce collector fatigue.
- Data quality depends as much on consistent execution across volunteer sessions as it does on the schema itself. Building a small network of trained, reliable, consistent student leaders, faculty, and campus community members -- trained specifically on `field_data_collection_protocol.md` -- matters as much as any tooling decision. These leaders are the backbone of your project and will help ensure that volunteers collect accurate data and that a disconnect between the collection protocols and said volunteers is avoided.
- A deliberate partnership with the campus's newly developing GIS department is worth pursuing now rather than letting it happen informally -- internally, it's a path to longer-term technical support and hosting; a working, documented tree inventory is a genuine contribution to a department still establishing itself. Treat your partnerships with care and proper communication; these are people who care about your work and take time out of their schedules to help.
