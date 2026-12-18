# References & Prior Art

**Purpose:** This document records the external standards, tools, and comparable projects that informed decisions made elsewhere in this repo, so those decisions are grounded in outside precedent, and for the purpose of future reference and to communicate *why* a workflow/protocol choice was made for this project.

**How to use this file:** each entry states what it is, provides links to the source material, and names which
decision(s) in this repo it actually informed. 
Except for *## General Relevant Data/Reference Sources* which is used for inspirational or informative references for the project. When a new source gets referenced in conversation or in a doc, add it here rather than re-describing it inline elsewhere -- link back to this file instead.

---

## Metadata & accuracy standards

### ISO 19115 (Geographic Information — Metadata)
International standard for describing geospatial dataset metadata. Notably includes a
formal "Lineage" element for documenting a dataset's sources and processing history -- this
file is, in effect, a manual version of that same concept applied to the whole project.
<https://mappingsystemsauthority.com/geospatial-data-standards/> (overview of how ISO 19115,
FGDC CSDGM, and NSSDA relate to each other)
**Informed:** the general documentation structure of this repo; referenced in
`point_validation_SOP.md` §8 and the Orig_Latitude/Orig_Longitude/Coord_Edit_Date lineage fields in SCHEMA.md v3.

### FGDC CSDGM (Content Standard for Digital Geospatial Metadata, 1994) *## Double Check Relevance!*
The U.S. federal geospatial metadata standard that predates ISO 19115 and remains active for
legacy federal datasets.
<https://mappingsystemsauthority.com/geospatial-data-standards/>
**Informed:** same as above — `point_validation_SOP.md` §8.

### NSSDA (National Standard for Spatial Data Accuracy, FGDC-STD-007.3-1998)
Federal methodology for reporting positional accuracy as RMSE at a 95% confidence level,
rather than a single bare accuracy number. 

*Note: This confidence level percentage may be revised (lowered) to meet the realistic compromisses set
forth by the project's goals of accessibility and repeatability with the goal of staying mindful of consumer grade GNSS units that may realistically be used within the field data collection methodology*

<https://www.fgdc.gov/standards/projects/accuracy/part3/index_html>
**Informed:** `data-dictionary.md`'s "Resolved conflict #2" -- separating the collection-time
floor, dataset classification tiers, and project-level accuracy goal instead of treating
them as one contradictory number; directly referenced in `point_validation_SOP.md` §8.

---

## Comparable tools & schema models

### USDA Forest Service i-Tree suite
Peer-reviewed software suite (Eco, Streets, Canopy, and others) used by municipalities,
universities, and volunteers nationwide for tree inventory and ecosystem-benefit analysis.
<https://www.itreetools.org> · <https://research.fs.usda.gov/products/dataandtools/i-tree>
**Informed:** `SCHEMA.md`'s Overview section (cites i-Tree-inspired workflows); general
influence on which attributes this project tracks (species, DBH, condition, canopy).

### OpenTreeMap (Azavea)

Open-source software for collaborative, geography-enabled urban tree inventory, used by municipal and community tree-map projects (PhillyTreeMap, UrbanForestMap, TreeMapLA, and others) to let a mix of professionals and public volunteers contribute to the same inventory. <https://github.com/OpenTreeMap/otm-core> 
**Informed:** the general feasibility of a mixed professional/volunteer contribution model for this project's own dataset -- a comparable open-source precedent for combining crowd-sourced and professionally-verified tree records, distinct from Esri's managed solution below.

### Esri ArcGIS Solutions — Tree Management
Esri's packaged solution for municipal tree inventories: field data collection, inspection
workflows, condition tracking, and public-facing apps.
<https://doc.arcgis.com/en/arcgis-solutions/11.3/reference/use-tree-management.htm>
**Informed:** the overall shape of the `Status` field workflow (inventory → inspection →
condition → public map); the ESRI-path evaluation mentioned in `overview.md`.

### Davey Resource Group — TreeKeeper / QA-QC tree inventory practice
Professional urban forestry inventory provider (i-Tree team member) that runs field-collected
GIS data through a formal QA/QC pass before treating it as authoritative.
<https://www.davey.com/environmental-consulting-services/urban-community-forestry/tree-inventory-management/>
**Informed:** the general shape of `point_validation_SOP.md` (and the archived ArcPy script in its Appendix A) -- a defined QA/QC pass between raw field collection and an
authoritative dataset, the same pattern DRG uses professionally.

---

## Comparable institutional/campus tree inventories

### Iowa State University Campus Tree Inventory
A public, interactive GIS tree map maintained by Facilities Planning & Management, replacing
an older Excel + AutoCAD workflow.
<https://www.fpm.iastate.edu/planning_services/tree_inventory/>
**Informed:** this project's public web map ambitions & Facilities-operational access tier split
(`PROJECT_STATUS.md`, "Access tiers" section) -- ISU runs a near-identical structure at a
comparable institutional scale.

### University of Iowa — ICIGO student GIS program         *## Make Story map like this*
A student organization within UI's School of Earth, Environment & Sustainability that
conducts on-site tree studies and builds GIS-based digital tree inventory tools for partner
municipalities.
<https://iisc.uiowa.edu/colleges-and-departments/earth-environment-sustainability>
**Informed:** the volunteer/student-crew field collection model used in
`field_data_collection_protocol.md` -- a comparable student-driven data collection structure
at another Iowa institution.

---

## Comparable municipal case studies

### Washington, DC — Urban Forestry Administration (DDOT)
Moved from PDA-based manual field collection (error-prone, manually merged back at the
office) to real-time, mobile ArcGIS-based field collection.
<https://www.esri.com/about/newsroom/arcwatch/protecting-urban-forests-the-modern-way>
**Informed:** the rationale in `gps_best_practices_cheat_sheet.md` for routing some points to
the Garmin GPSMAP 65s workflow rather than relying on smartphone GNSS alone -- the same
"upgrade field hardware specifically where accuracy actually breaks down" logic that we went with for 
this project *(the Garmin track is ⚫ discontinued for this cohort)*

### City of Austin — GIS Tree Inventory (via Halff Associates) 
A schema-driven ArcGIS Enterprise tree inventory (~22,300 trees) requiring a minimum of one
leaf/bark photo and one tree-form photo per record, tracked via ArcGIS Field Maps and
Dashboards.
<https://www.esri.com/about/newsroom/arcwatch/counting-trees>
**Informed:** the `Photo` field requirement and general schema shape in `SCHEMA.md`; a
directly comparable scale and structure to this project's own inventory.

---

## ArcGIS Pro workflow references

### Esri — ArcGIS Pro and cloud storage (OneDrive / Google Drive)
Esri's support article (last published June 2024) explains why Pro projects and file geodatabases should not be worked on inside cloud-synced folders and suggests zipping geodatabases before upload. Esri's current Pro documentation (3.8) describes OneDrive use only with administrator-enabled "protected access" (Pro 3.8+). [Support article](https://support.esri.com/en/technical-article/000025605) · [Pro documentation](https://doc.esri.com/en/arcgis-pro/latest/get-started/use-arcgis-pro-with-onedrive.html) **Informed:** the workspace location rule and Drive snapshot (zip) policy in `gis/arcgis_pro_workflow.md` Section 0 and `gis/README.md`.

### Esri — Update existing point features based on new XY coordinates in ArcGIS Pro (KB 000034569)
Esri's documented method for moving existing points to new coordinates stored in fields, using Calculate Field on the Shape field. [Esri KB](https://support.esri.com/en-us/knowledge-base/how-to-update-existing-point-features-based-on-new-xy-c-000034569) **Informed:** the batch coordinate-correction method in `gis/arcgis_pro_workflow.md` Section 4 (Method B).

---

## Correction log

- **2026-07-20:** An earlier informal mention of a "UIC" (University of Illinois Chicago) campus tree-map project could not be verified on follow-up research and has been dropped. Replaced with the verified Iowa State and University of Iowa entries above.

## General Relevant Data/Reference Sources

### PBS Terra - EXTREME  HEAT Is Getting Worse, and It Will Reshape Earth FOREVER 
***"Extreme heat is the deadliest kind of weather on Earth. Even as deaths from most weather decline, heat-related mortality is on the rise. Part of the reason? The very nature of extreme heat is changing. Climate change has unleashed a dramatic increase in dangerous “wet-bulb” events, when heat and humidity combine to overwhelm the human body’s ability to cool itself. In these episodes, we explore how extreme heat has begun redrawing the map of where humans can safely live, and the dangers and adaptations facing us in this new world."***
PBS video on our current understanding of Urban Heat Islands in the US, their enviornmental & socio-economic causes, study, and potention resolutions.
<https://www.youtube.com/watch?v=GL3YUDYWcTI>