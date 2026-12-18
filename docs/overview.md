# Project Overview

## Background

This project expands a 2022 campus tree inventory initiative into a full GIS-based system for mapping and potentially managing campus trees. It integrates existing Arboreal tree app collection data (tagged trees, GPS points, attributes) with ongoing in-field verification to fill gaps in the original dataset. The end goal is a centralized, interactive geospatial database usable both operationally (Facilities maintenance and planning) and educationally (faculty, students, and public access).

## Why this matters

Campus trees carry ecological, educational, and aesthetic value. Reliable, accessible tree data supports maintenance planning, research, and climate resilience reporting, and advances institutional environmental stewardship goals.

## Stakeholders 

| Group | Role |
|---|---|
| Fellow & Project Team | Project coordination and GIS development |
| Facilities Department | Tree care, maintenance, and qualitative data updates |
| Sustainability | Landscape design, carbon monitoring, sustainability reporting |
| Faculty & Students | Research and education (read/extraction access) |
| General Public | Community education via the public datasheet and, in a future cohort, a public web map (read-only) |

## Objectives

See [`PROJECT_STATUS.md`](../PROJECT_STATUS.md) for current status of each. The eight objectives for 2026:

1. GPS Accuracy Testing & Integration
2. Spatial Accuracy Finalization
3. Field Data Collection Optimization (Fall Readiness)
4. GIS Protocol Standardization
5. Web Map & Visualization Stability — ⚫ discontinued for this cohort
6. Multi-Stakeholder Integration — ⚫ discontinued for this cohort
7. Mentorship & Shadowing Program (Possible Fall Launch) — ⚫ discontinued for this cohort
8. Documentation & Knowledge Repository (this repository)

## Measurable outcomes (from the project proposal) *## Revise his after master sweep and mapping redo*

| Outcome | Target |
|---|---|
| Tree data coverage | 100% of existing + newly identified trees verified and mapped; GPS accuracy ±2 m |
| Data integration & quality | All Arboreal, GPS, and field data integrated into one standardized GIS dataset after QA/QC |
| GIS system established | One authoritative ArcGIS Pro feature class (WGS 84 storage, UTM Zone 11N working copy), created, projected, and validated (`gis/arcgis_pro_workflow.md`), fed by a staged raw → clean → GIS pipeline. Every location correction is logged with the original coordinates preserved. Public datasheets are dated exports generated from the feature class. Documented step by step so another community college can repeat it. |
| Mapping deliverables | Interactive + static web map -- ESRI-based; ⚫ discontinued for this cohort (`PROJECT_STATUS.md`) |
| Operational use | Facilities/Sustainability staff trained and using GIS tools *(Facilities access ⚫ discontinued for this cohort)* |
| Educational impact | Used in ≥2 courses/research projects; public map online *(public map ⚫ discontinued for this cohort; datasheet export instead)* |
| Sustainability impact | Tree data linked to carbon/green-asset tracking and reporting |

## Data sources

- **Arboreal software exports** — species, DBH, height, condition
- **Physical tree tags** — metal tags linking field observations to digital records
- **Imagery layers & basemaps** — aerial imagery, building footprints, land use
- **GPS coordinates** — from the 2022 inventory and forward, pending QA/QC before GIS integration (this is what `protocols/point_validation_SOP.md` addresses)

## Platform direction 

This cohort works in the ESRI path: ArcGIS Pro for the authoritative dataset and analysis, web mapping (ArcGIS Online) is ⚫ discontinued for this cohort (see PROJECT_STATUS.md). The open-source path (QGIS + qgis2web) was removed as an objective for this cohort (docs/SCHEMA.md) and remains an option for a future cohort.

*(Note: Future team(s) of this project, or from outside campuses, will be free to implement an open-source path as they see fit), This is your project and can scale as you please based on your school, resources, and goals for your project.*

## The GIS system: how data flows

```mermaid
flowchart TD
    A[Raw field export] --> B["01_raw<br/>(unchanged archive)"]
    B --> C["02_clean<br/>(clean + reconcile)"]
    C --> D["ArcGIS Pro feature class<br/>(authoritative)"]
    D --> E["Web map / analysis / reporting"]
    D --> F["04_exports<br/>tree_inventory_YYYY-MM-DD.csv"]
    F --> G["data/exports/<br/>(public tier, after review)"]
```

- The feature class is the single source of truth. Locations and attributes are corrected there only (`gis/arcgis_pro_workflow.md`).
- Raw files are never edited. Spreadsheets are dated exports, never a second master.
- Setup and rules: `gis/README.md` and `docs/SCHEMA.md` (Data Governance Rules).

## Documentation approach

Working notes, daily logs, and in-progress drafts are kept in private at the discretion of the project team. A protocol or piece of documentation moves into this public repository only once it's stable enough that someone else could follow it *"without the author in the room"* as a polished repeatable and user-friendly record for reference/inspiration. 
