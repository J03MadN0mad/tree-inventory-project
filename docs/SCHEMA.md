# **Tree Inventory GIS Schema Reference**

### Campus Tree Inventory & Climate Action Mapping Project

---

## **Document Status**

- **Version:** 3 — Updated 2026-12-17
- This is the **single authoritative schema reference** for this project's tree dataset: the attribute data per tree that we are interested in collecting, as stored in the authoritative GIS feature class and exported to the mastersheet. `Field_Guide_Reference.md` was formally retired as of v2 and remains in the repo only as a deprecated historical record; it should not be treated as a live source. See that file's deprecation notice for the reasoning.
- **Change from v2 (2026-12-17):**
  - Added `Orig_Latitude`, `Orig_Longitude`, and `Coord_Edit_Date` so a corrected point keeps the coordinates originally captured and a record of when it was corrected.
  - Added `Imagery_Corrected` to the `Collection_Method` domain.
  - Rewrote **Data Governance Rules**: the WGS 84 feature class is the single authoritative dataset; the mastersheet is a dated export generated from it.
  - Clarified rules for `Tree_ID` import (re-padding), `Tag_ID` (`"None"`), and `New_2025` (fixed label).
  - `Duplicate_Candidate` is now set by the automated duplicate check in ArcGIS Pro (Find Identical). The ArcPy script that originally set it (`point_validation_toolkit.py`) was **discontinued in Dec 2026 due to project time constraints** and removed from the repo. It was never run against real data and remains in git history; a future project may restore and adapt it at its own discretion (`protocols/point_validation_SOP.md`, Appendix A).
- **Change from v1 (2026-07-20):** Added `Duplicate_Candidate` to the `Status` domain below -- an automated-QA-only flag (never field-confirmed, never auto-deletes). This formalized what was previously only a recommendation in `data-dictionary.md`.

---

## **Overview**

This document defines the authoritative schema for this project's campus tree inventory GIS database. It is designed to support:

- Field data collection (Arboreal / mobile GIS)
- Data management (the authoritative feature class, with an Excel/CSV mastersheet exported from it)
- Spatial analysis (ArcGIS Pro) *## Removed QGIS as that objective will not be fulfilled this cohort.*
- Web mapping (ArcGIS Online) *## Discontinued for this cohort (project time constraint, Dec 2026); see `PROJECT_STATUS.md`*
- Long-term tree asset management and climate reporting

The schema follows best practices from:

- Urban forestry GIS standards
- ESRI data models
- Campus-scale inventory systems (e.g., i-Tree, OpenTreeMap-inspired workflows)

---

# **Field Definitions**

## **Identification Fields**

### **Tree_ID**

- **Type:** Text (String)

- **Required:** Yes

- **Description:** Permanent unique identifier for each tree record.

- **Rules:**

  * Must be unique
  * Never reassigned or reused
  * Must be stored/imported as *Text*, never Number -- both formats below use leading zeros that a numeric type will silently strip; this may affect how the GIS reads and displays this.
  * **Re-pad on import:** if a spreadsheet export shows purely numeric tagged IDs (for example `1` or `289`), a numeric read has already stripped the leading zeros. Re-pad them to four digits as text (`0001`, `0289`) before any comparison or load.

- **Format Examples:**

  * `0001` -- tagged tree: 4-digit, zero-padded, sequential *## Double check this via the master sheet*
  * `UT-001` -- untagged tree ("UT" = Untagged): `UT-` prefix + 3-digit, zero-padded, sequential

- **Purpose:** Primary key for GIS joins and long-term tracking *See `arcgis_pro_workflow.md` for explanation and practice of GIS join* *## Validate this later*

---

### **Tag_ID**

- **Type:** Text (String)

- **Required:** No

- **Description:** Physical tag attached to tree.

- **Rules:**

  * May match Tree_ID
  * Use `"None"` if missing. A blank `Tag_ID` on import (for example, for `UT-###` untagged trees) is filled with `"None"`.
  * `"None"` is a placeholder, not a tag: duplicate-`Tag_ID` checks must ignore it.

- **Purpose:** Field identification reference

---

## **Species Information**

### **Species**

- **Type:** Text (String)
- **Required:** Yes (if known)
- **Description:** Scientific (binomial) species name.
- **Example:** *Acer saccharum*
- **Purpose:** Standardized ecological classification

---

### **Common_Name**

- **Type:** Text (String)
- **Required:** No
- **Description:** Public-friendly tree name.
- **Example:** Sugar Maple
- **Purpose:** Web map usability

---

## **Tree Measurements**

### **DBH_in**

- **Type:** Float (Double)

- **Required:** No

- **Units:** Inches

- **Description:** Diameter at Breast Height (1.37m / 4.5 ft).

- **Rules:**

  * Numeric only
  * No units stored in field

- **Purpose:** Biomass and carbon estimation

---

### **Perpendicular_Height_m**

- **Type:** Float
- **Units:** Meters
- **Description:** Vertical tree height measurement.

---

### **Inclination_deg**

- **Type:** Float
- **Units:** Degrees
- **Description:** Lean angle of tree from vertical.

---

### **Inclined_Height_m**

- **Type:** Float
- **Units:** Meters
- **Description:** Height adjusted for lean.

---

### **Crown_Width_m**

- **Type:** Float
- **Units:** Meters
- **Description:** Average canopy width. *## Confirm if truly average or just 1 measurement of one tree*

---

### **Crown_Base_Height_m**

- **Type:** Float
- **Units:** Meters
- **Description:** Height from ground to lowest live branch.

---

## **Condition & Status**

### **Condition**

- **Type:** Text (Domain Controlled)

- **Required:** Yes

- **Allowed Values:**

  * Good
  * Fair
  * Poor
  * Dead
  * Remove

- **Purpose:** Tree health classification

---

### **Status** *## Sweep Mastersheet for this*

- **Type:** Text (Domain Controlled)
- **Required:** Yes
- **Description:** Workflow tracking field for validation.

#### **Allowed Values & Definitions**

- **Existing**

  * Verified in field, matches ID and tag

- **Needs_Verification**

  * Default for legacy data not yet field-checked *## Run ALL pre-2025 for this this weekend?*

- **Missing_Tag**

  * Tree present, tag missing/damaged/illegible

- **New_2025**

  * Newly added tree (post-2022 dataset) *##confirm all these for 2025+ have this*
  * Fixed label: applies to every tree added after the 2022 baseline, regardless of the year it was added. The `Date` field records when.

- **Uncertain_Location**

  * GPS error >3–5m or unclear placement *## mindful of this during sweep*

- **Duplicate_Candidate**

  * Automated QA flagged this record as sharing a near-identical location, and/or a duplicate `Tag_ID` (excluding `"None"`), with another record.
  * Set only by desk-based validation (the automated duplicate check in ArcGIS Pro, Find Identical) -- never a field-confirmed state.
  * *Automation note:* the ArcPy script that originally set this flag is discontinued and archived in git history. A future project may pick it up at its own discretion (`protocols/point_validation_SOP.md`, Appendix A).
  * *CRITICAL*: Requires human review before any deletion. Never auto-removed.
  * As a reminder: it is generally good practice to never delete data that is collected. Even when the data is incorrect (storing bad data ≠ using bad data), it's best to keep it stored somewhere within your private Drive or chosen form of project data storage.

- **Removed**

  * Tree no longer present

---

## **Location Data**

### **Latitude**

- **Type:** Float (Double)
- **Units:** Decimal Degrees
- **Example:** 33.971611
- **Purpose:** Web mapping and GPS compatibility
- **Rule:** Must always equal the point's geometry in the feature class. After a location is corrected, refresh this value from the geometry (`gis/arcgis_pro_workflow.md` Section 4).

---

### **Longitude**

- **Type:** Float (Double)
- **Units:** Decimal Degrees
- **Example:** -117.383740
- **Rule:** Same as `Latitude`.

---

### **Orig_Latitude**

- **Type:** Float (Double)
- **Units:** Decimal Degrees
- **Required:** No (filled the first time a location is corrected)
- **Description:** Latitude as originally captured, preserved when a point's location is corrected after field or remote verification. Never overwritten once filled.
- **Purpose:** Lineage -- shows how far a point moved and why the dataset can be defended.

---

### **Orig_Longitude**

- **Type:** Float (Double)
- **Units:** Decimal Degrees
- **Required:** No (filled the first time a location is corrected)
- **Description:** Longitude as originally captured. Same rules as `Orig_Latitude`.

---

### **Coord_Edit_Date**

- **Type:** Date
- **Format:** YYYY-MM-DD
- **Required:** No (filled when a location is corrected)
- **Description:** Date of the most recent location correction.

---

### **Altitude_m**

- **Type:** Float
- **Units:** Meters
- **Description:** Elevation above sea level

---

### **GPS_Accuracy_m**

- **Type:** Float

- **Units:** Meters

- **Description:** Estimated positional accuracy at time of capture

- **Use:**

  * ≤3m → Verified
  * 3–5m → Conditional *## Needs verification via remote validation?*
  * > 5m → Needs correction

- *## Open item: decide what value an imagery-corrected point carries, so an old poor reading doesn't re-flag a corrected point (`protocols/point_validation_SOP.md`).*

---

### **Collection_Method**

- **Type:** Text (Domain Controlled)
- **Allowed Values:** Smartphone_GNSS, Garmin_GPSMAP_65s, Imagery_Corrected
- **Required:** No
- **Description:** Device or method that produced this point's **current** coordinates. `Imagery_Corrected` means the location was moved after remote verification (`protocols/point_validation_SOP.md` Section 5).
- **Purpose:** Lets GPS Accuracy Testing (Objective 1) compare device performance, and shows which points were corrected from imagery.
- **Note:** The Garmin GPSMAP 65s hardware workflow is discontinued for this cohort (`PROJECT_STATUS.md`). `Garmin_GPSMAP_65s` stays in the domain for any data already collected and for a future cohort.

---

## **Metadata Fields**

### **Date**

- **Type:** Date
- **Format:** YYYY-MM-DD
- **Description:** Date of observation

---

### **Time**

- **Type:** Text or Time
- **Format:** HH:MM (24-hour)
- **Description:** Time of observation

---

### **Surveyor_Name**

- **Type:** Text
- **Description:** Person or team collecting data

#### Due to privacy concerns, the decision to collect this data is purely at the discretion of the project team.

---

## **Media & Notes**

### **Notes**

- **Type:** Text
- **Description:** Field notes, anomalies, or comments

---

### **Photo**

- **Type:** Text (URL or file path)
- **Description:** Link to tree image

---

# **Coordinate System Standard**

- **Primary Storage:** WGS 84 (EPSG:4326). This is generally the default for data collected from Arboreal and GPS units.
- **Working Projection:** UTM Zone 11N (WGS 84). A working copy generated from the WGS 84 feature class with the `Project` tool, used for distance-based QA. It is never edited by hand.
- **Rule:** All spatial data must align with the project CRS (Coordinate Reference System) before analysis.

---

# **Data Governance Rules**

- Tree_ID is the **authoritative key**

- The **WGS 84 feature class** (File Geodatabase) is the **single authoritative dataset** once data is loaded into the GIS. Master dataset stored as:

  * File Geodatabase (ArcGIS)
  * GeoPackage (optional open-format backup)

- CSV/Excel files are **non-authoritative** (read-only for GIS geometry). The mastersheet is a **dated export** (`tree_inventory_YYYY-MM-DD.csv`) generated from the feature class. It is never edited by hand and never flows back into the feature class.

- Edits must occur in the GIS environment, not in raw CSV or the exported mastersheet. Fix the feature class, then re-export.

- Location corrections are made on the WGS 84 feature class only. The original coordinates are preserved in `Orig_Latitude` / `Orig_Longitude`, and `Coord_Edit_Date` is set. Procedure: `gis/arcgis_pro_workflow.md` Section 4.

- Spreadsheets returned by other people (for example Facilities) are a **new input batch** (`gis/data_integration_checklist.md`). They never replace the feature class.

- Public-facing exports leave out `Notes` and `Surveyor_Name`.

---

# **Versioning & Updates**

- Each update cycle must:

  * Preserve previous records
  * Log changes to Status field
  * Preserve previous versions as dated exports (`tree_inventory_YYYY-MM-DD.csv`) and dated zip snapshots of the geodatabase (`gis/README.md`)
  * Record verification date (future field recommended) *## Incorporate this into official mastersheet*

---

# **Summary**

This schema ensures:

- Data consistency across platforms
- Defensible spatial accuracy
- Scalable field workflows
- Long-term usability for campus operations, climate action planning, and climate analysis
