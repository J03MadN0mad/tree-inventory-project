# ArcGIS Pro Mapping & Analysis Workflow

**Campus Tree Inventory Project**

> **Last verified:** 2026-11-12 · **ArcGIS Pro version:** 3.7.x *(replace `x` with the exact build shown on Project → About; see Section 0, Part C)*

## Overview

This document covers the hands-on ArcGIS Pro procedure for turning validated tabular data into the project's actual spatial deliverables: the point feature class, NDVI vegetation analysis, and (later) the published web map. Where `gis/database_development_workflow.md` covers *getting data ready* for the GIS, this document picks up from there, *inside* ArcGIS Pro itself.

This is also the one document in this repo most likely to keep growing in your own hands rather than the current project's: it's written to be extended with your specific ArcGIS Pro setup, tool parameters, and any project-specific quirks, so a future fellow or project lead can repeat exactly what you did rather than reconstruct it from a generic ArcGIS tutorial.

---

<details open>
<summary><strong>0. Workspace & Project Setup (do once, before Section 1)</strong></summary>

**Goal:** Create a folder structure and a new ArcGIS Pro project so that every later step has a known place for its inputs, outputs, and screenshots.

**Why this matters**

- **Traceability.** A tree dataset is only defensible if you can show where every value came from. Keeping *raw → cleaned → GIS → exports* in separate folders means any result can be re-created from the untouched originals. This is the same idea as the "lineage" element of ISO 19115 recorded in `docs/REFERENCES.md`.
- **Protection.** A GIS database is made of many small files that change constantly while ArcGIS Pro runs, so *where* you store it matters (Part B).
- **Repeatability.** A future fellow can build the identical structure and follow the rest of this document without guessing.

**Plain-language glossary**

| Term | What it means here |
|---|---|
| **Workspace** | The one folder on your computer that holds everything for this project (`C:\GIS\TreeInventory\`). |
| **Project file (`.aprx`)** | ArcGIS Pro's save file. It remembers your maps, layer colors, and *links* to data. It does **not** contain the data itself. If the data moves, the links break (see `gis/README.md`, "Reconnecting data sources"). |
| **File geodatabase (`.gdb`)** | A folder ending in `.gdb` that ArcGIS treats as one database. It looks like a folder full of cryptically named files. Never open, rename, or delete files inside it using File Explorer. Manage it only through ArcGIS Pro's **Catalog** pane. |
| **Toolbox (`.atbx`)** | A file that holds custom tools and models. Pro creates an empty one automatically. We don't use it yet. |
| **CSV** | A plain-text table. Pro can read it, but it is not a real GIS dataset. |
| **Read-only** | A Windows file setting that prevents accidental changes to a file. |
| **Synced folder** | A folder that OneDrive, Google Drive, or Dropbox automatically copies to the cloud. |

---

**Part A — Create the folders**

1. Open **File Explorer** and go to the **C:** drive.
2. Right-click an empty space → **New → Folder**. Name it `GIS`.
3. Open `GIS` and create a folder named `TreeInventory`.
4. Inside `TreeInventory`, create these five folders, named exactly:

| Folder | What goes in it | Rule |
|---|---|---|
| `01_raw` | Original exports exactly as received (Excel mastersheet, Arboreal CSV exports). | **Never edit.** Mark files read-only (Part D). |
| `02_clean` | **Inputs to Pro only:** cleaned legacy CSV, cleaned new field-collection batches, coordinate-corrections tables, each with a short change log. | Cleaning happens *before* ArcGIS Pro. Nothing exported *from* Pro is saved here. |
| `03_gis` | The ArcGIS Pro project (`.aprx`), its geodatabase (`TreeInventory.gdb`), and its toolbox. | Only Pro-generated items live here. |
| `04_exports` | **Outputs from Pro only:** the dated datasheet (`tree_inventory_YYYY-MM-DD.csv`), flagged-point tables, map images. | Never hand-edit an export; fix the feature class and re-export. Public-tier files are reviewed, then copied to `data/exports/`. |
| `05_screenshots` | Numbered screenshots documenting each step. | Name them `StepNN_description.png`, for example `Step02_xy_table_to_point_params.png`. |

**One-way flow:** `01_raw` → `02_clean` → ArcGIS Pro (`03_gis\TreeInventory.gdb`) → `04_exports`. Nothing flows backwards. The feature class is the single source of truth (Section 2); an exported spreadsheet is a dated snapshot, not a second editable copy.

**One-way data flow.** Data moves in one direction only:

`01_raw` → `02_clean` → ArcGIS Pro (`03_gis\TreeInventory.gdb`) → `04_exports`

Nothing flows backwards. Once data is loaded, the feature class in the geodatabase is the single source of truth (Section 2). A spreadsheet exported from it is a dated snapshot, not a second editable copy. Two editable copies would drift apart, the same kind of drift that produced the earlier schema conflicts recorded in `docs/data-dictionary.md`.

*If Windows will not let you create a folder at the root of `C:\`, use `C:\Users\<your username>\GIS\TreeInventory\` instead and substitute that path everywhere below. Do not use Desktop, Documents, or Downloads (Part B).*

---

**Part B — Where the workspace must (and must not) live**

Keep the workspace on a **local drive**, in a folder that is **not synced to the cloud**, and **outside your git repository folder**.

- **Not in OneDrive, Google Drive, or Dropbox.** Esri's support guidance describes problems when ArcGIS Pro works inside cloud-synced folders: geodatabase files may not all be present locally, and the sync service can lock files while Pro is trying to write to them. See [Esri: ArcGIS Pro and Cloud Storage Services](https://support.esri.com/en/technical-article/000025605).
- **Version matters.** Esri's current documentation describes working in OneDrive only when an administrator has enabled "protected access," a feature that requires **ArcGIS Pro 3.8 or later**. On earlier versions, Esri warns that data stored on OneDrive is not protected from simultaneous access and may suffer data loss or corruption. See [Esri: Use ArcGIS Pro with Microsoft OneDrive and SharePoint](https://doc.esri.com/en/arcgis-pro/latest/get-started/use-arcgis-pro-with-onedrive.html). This project was set up on 3.7, so we stay local.
- **Not in Documents or Desktop.** Pro's default save location is your **Documents** folder, and on many managed computers Documents and Desktop are automatically synced to OneDrive. Always browse to the workspace folder manually when creating a project.
- **Python scripts are not protected.** Esri notes that the protections Pro provides for OneDrive files do not apply when a Python script reads them. `point_validation_toolkit.py` (Section 5 of the SOP) is an ArcPy script, so keeping the data local removes that risk entirely.
- **Not inside the git repository folder.** The repo is for lightweight, versionable files only (see `gis/README.md`). Keep the workspace as a separate folder from your cloned repo.

**How to check a folder is not synced:** look at the File Explorer address bar. If the path contains "OneDrive" (for example `C:\Users\you\OneDrive - College\...`), or the folder shows a cloud or green-check icon, it is synced; move the workspace. A path beginning `C:\GIS\` is safe.

---

**Part C — Record the ArcGIS Pro version**

1. In ArcGIS Pro, click the **Project** tab.
2. Click **About** (it may read "About ArcGIS Pro"). Note the full version number, for example `3.7.0`.
3. Optional but useful: click **Licensing** and note the license level (Basic, Standard, or Advanced).

**Where to record it** (two places, no others):

1. **Screenshot:** save the About page as `05_screenshots\Step00_about_pro_version.png`. Crop out any account name or email.
2. **This file:** type the exact version into the **"Last verified"** line at the top of this document.

Do not store the version inside the geodatabase or in a separate text file. One authoritative line in this document is easier to keep correct. When ArcGIS Pro updates, change the line only after re-running the steps that might behave differently.

---

**Part D — Put the source files in the right folders**

1. Copy the original Excel mastersheet and CSV export into `01_raw`.
2. In File Explorer, right-click each file in `01_raw` → **Properties** → check **Read-only** → **OK**.
3. Copy the CSV into `02_clean`. All cleaning edits (Step 1) are made on **this copy**, never on the original.
4. Do **not** leave the Excel or CSV files in `03_gis`. That folder is for Pro-generated items only.

**What goes where**

| Question | Answer |
|---|---|
| Where do CSV edits happen? | In `02_clean`, before ArcGIS Pro. Pro doesn't edit CSVs. |
| Where do edits inside Pro go, including corrected coordinates? | The WGS 84 feature class in `03_gis\TreeInventory.gdb` (authoritative). |
| Corrected coordinates arrive as a spreadsheet? | Original in `01_raw`, cleaned copy in `02_clean`. It's an input applied to the feature class (Section 4). |
| Can an export become the official datasheet? | Yes. Save it in `04_exports` as `tree_inventory_YYYY-MM-DD.csv`, never in `02_clean`, never hand-edited. |
| Someone sends back an edited spreadsheet? | Treat it as a new input batch (`gis/data_integration_checklist.md`). |

---

**Part E — Create the ArcGIS Pro project**

1. Open ArcGIS Pro. On the start page, under **Blank Templates** (or **Project → New**), click **Map**.
2. In the **Create a New Project** dialog:
   - **Name:** `TreeInventory`
   - **Location:** click **Browse** and select `C:\GIS\TreeInventory\03_gis`
   - **Uncheck** "Create a new folder for this project"
3. Click **OK**.
4. Press **Ctrl+S** to save.

*Why uncheck the box?* When it is checked, Pro creates an extra `TreeInventory` folder inside `03_gis`, so every path becomes `03_gis\TreeInventory\...` and no longer matches this document.

---

**Part F — Back up to Google Drive (snapshots, not sync)**

Google Drive is the project's **archive and handoff** location. It is not where you work.

| Item | Put on Drive? |
|---|---|
| `01_raw`, `02_clean`, `04_exports`, `05_screenshots` | Yes. Upload copies. These are plain files and safe to store there. |
| `03_gis` (the Pro project and geodatabase) | **Only as a zipped snapshot.** Never a live, synced copy. |

**To make a snapshot**

1. **Close ArcGIS Pro** (so no files are locked).
2. In File Explorer, right-click the `03_gis` folder → **Send to → Compressed (zipped) folder**.
3. Rename it `TreeInventory_03_gis_YYYY-MM-DD.zip` (for example `TreeInventory_03_gis_2026-11-12.zip`).
4. Upload the zip to the project's Drive archive folder.

Esri's support guidance also recommends zipping file geodatabase folders before uploading them to cloud storage.

**To restore on another computer:** download the zip, extract it to `C:\GIS\TreeInventory\03_gis`, and open the `.aprx`. Using the same path on every computer avoids broken data links.

**Privacy:** raw data includes the `Notes` field, which can contain surveyor names (see `docs/data-dictionary.md`). Share the Drive archive folder with named project members only, not with "anyone with the link."

---

**Expected result**

`C:\GIS\TreeInventory\` contains the five numbered folders. `03_gis` typically contains `TreeInventory.aprx`, `TreeInventory.gdb`, `TreeInventory.atbx`, and `Index` and `ImportLog` folders. `01_raw` holds read-only originals; `02_clean` holds your working CSV copy.

**How to verify it worked**

- In File Explorer, the project path reads `C:\GIS\TreeInventory\03_gis\TreeInventory.aprx` with no extra nested `TreeInventory` folder.
- In ArcGIS Pro, open the **Catalog** pane → **Project** tab → **Databases**. `TreeInventory.gdb` is listed. Right-click it → **Show in File Explorer**; it should open the `03_gis` folder.
- The About page shows the version you recorded.

**Common pitfalls**

- **"Create a new folder for this project" left checked** nests everything one level deeper than this document says.
- **A synced location** (OneDrive, Documents, Desktop, a Drive-synced folder) risks locked or corrupted geodatabase files.
- **Spaces or a leading number in a geodatabase or feature class name** can cause tool errors. The numbered *folder* names above are fine.
- **Source files left in `03_gis`.** Move originals to `01_raw`. If a file was already added to a Pro map, remove it from the map's **Contents** pane first so Pro isn't left pointing at the old location.
- **Handling the geodatabase in File Explorer.** Don't rename, move, or delete files inside `TreeInventory.gdb`. Use the Catalog pane. The only exception is copying or zipping the **entire** `03_gis` folder while Pro is closed.
- **Screenshots can expose private information.** Attribute tables may show surveyor names in `Notes`, and Licensing or About pages may show account details. Hide or crop before saving.
- **"Output already exists" errors on a rerun.** Rename the new output with a version suffix such as `_v2` instead of turning on overwrite. A loud error protects your audit trail.

**Screenshots to capture** (save in `05_screenshots`)

1. `Step00_workspace_folders.png`: File Explorer showing the five folders, address bar visible
2. `Step00_about_pro_version.png`: the About page (crop out account details)
3. `Step00_new_project_dialog.png`: the New Project dialog with the checkbox unchecked
4. `Step00_catalog_show_in_explorer.png`: Catalog pane showing `TreeInventory.gdb` and its location

</details>

<details>
<summary><strong>1. Data Import (CSV → GIS)</strong></summary>

**Step 1 -- Load CSV**

Add the cleaned, Master-tier CSV (from your `02_clean` folder, see Section 0; and `gis/database_development_workflow.md` Section 2) to the ArcGIS Pro project. At this stage it's still just a table -- no geometry yet.

**Step 2 — Create XY points**

- **Tool:** `XY Table To Point`
- **Inputs:** X = `Longitude`, Y = `Latitude`
- **Coordinate system:** WGS 84 (EPSG:4326) -- this must match the Coordinate Refence System (CRS) the coordinates were actually captured in (see `SCHEMA.md`'s Coordinate System Standard); setting the wrong input CRS here doesn't throw an error, it just silently places every point in the wrong location.

**Important rule:** CSV layers are read-only for spatial editing. Once points exist as a CSV-backed layer, don't edit their geometry directly in that layer, that's what Section 2 (below) exists to fix.

</details>

<details>
<summary><strong>2. Create Authoritative Feature Class</strong></summary>

A CSV-backed XY layer isn't a real feature class — it's a live read of a text file, which is fragile (move the CSV, break the layer) and, per Section 1's rule, not something you can edit directly. To fix both problems in one step:

1. Export the XY points layer to a proper **Feature Class** inside a File Geodatabase
2. From this point forward, *that* feature class -- not the original CSV -- is the editable, authoritative dataset described in `gis/database_development_workflow.md`'s Core Principle

*This is the exact moment data stops being "staging" and becomes "the GIS."*

**One source of truth.** From here on, the WGS 84 feature class (`TreePoints_WGS84`; final name set in Step 2) is authoritative. The UTM Zone 11N copy (Section 3) is generated from it and never edited by hand. A CSV or Excel datasheet is an export, not a second master.

</details>

<details>
<summary><strong>3. Projection Management</strong></summary>

The storage and working projections are defined, authoritatively, in `SCHEMA.md`'s Coordinate System Standard (Primary storage: WGS 84 · Working projection: UTM Zone 11N) and explained in more depth in `data-dictionary.md`'s coordinate system note, including *why* it matters: `point_validation_toolkit.py`'s distance-based checks (duplicate detection, boundary checks) assume projected meters and will silently misbehave if run against unprojected lat/long. This document doesn't restate those values; here's the actual tool step, which is specific to this document:

- **Tool:** `Project` (Data Management Tool)
- Run this to produce the UTM Zone 11N working copy that the validation script actually gets pointed at. The WGS 84 version stays the permanent storage format; the UTM 11N version is generated from it, not maintained as a separate parallel dataset.

</details>

<details>
<summary><strong>4. Feature Editing</strong></summary>

Once points exist as a proper feature class, geometry and attributes are corrected here -- the "editing happens in the GIS environment" half of `SCHEMA.md`'s Data Governance Rules.

> **Status:** drafted from Esri documentation; **not yet run on project data.** After the first real run, replace this line with "Verified on YYYY-MM-DD (ArcGIS Pro 3.7.x)."

**A location may be changed only after** field verification (a crew re-measured it) or remote verification under `point_validation_SOP.md` Section 5.

**Rules**

1. **Edit the WGS 84 feature class, never the UTM copy.** The UTM copy is regenerated with `Project` (Section 3); re-run it after each editing session.
2. **Back up first.** Catalog pane: right-click the feature class → Copy, right-click the geodatabase → Paste, rename with the date (`TreePoints_WGS84_backup_YYYY-MM-DD`).
3. **Keep the original coordinates.** The first time a point is corrected, copy `Latitude`/`Longitude` into `Orig_Latitude`/`Orig_Longitude`.
4. **Refresh `Latitude`/`Longitude` after moving a point.** Moving a point changes only its geometry, not those columns. Run Calculate Geometry Attributes on the edited rows: X coordinate → `Longitude`, Y coordinate → `Latitude`, coordinate system GCS WGS 1984, format decimal degrees.
5. **Record the change:** update `Collection_Method`, fill `Coord_Edit_Date`, add a line to `Notes`.

**Method A: one or a few points (imagery)**

1. Edit tab → Features group → Modify; in the Modify Features pane, search for **Move**.
2. Drag the selected point onto the correct tree, then Edit tab → Save.
3. Follow rules 3-5.

**Method B: many points, or exact re-measured coordinates**

1. Make a table with `Tree_ID`, `New_Longitude`, `New_Latitude` (WGS 84 decimal degrees). Original in `01_raw`, cleaned copy in `02_clean`.
2. Add it to the map and join it to the feature class on `Tree_ID` (right-click the layer → Joins and Relates → Add Join).
3. Select only matching rows (Select By Attributes: `New_Longitude` is not null). Calculate Field changes only selected rows.
4. Calculate Field: `Orig_Latitude` = `!Latitude!`, `Orig_Longitude` = `!Longitude!` (where still empty).
5. Right-click the **Shape** field → Calculate Field, Python 3 ([Esri KB 000034569](https://support.esri.com/en-us/knowledge-base/how-to-update-existing-point-features-based-on-new-xy-c-000034569)). Test on one point first:

```python
# Expression (insert field names by double-clicking them in the field list):
XYsetVALUE(!Shape!, !<New_Longitude>!, !<New_Latitude>!)

# Code block:
def XYsetVALUE(Shape, X_field, Y_field):
    point = Shape.getPart(0)
    point.X = X_field
    point.Y = Y_field
    return point
```

6. Remove the join, do rules 4 and 5, then re-run `Project` (Section 3).

**Updating attributes**, at minimum: `Status`, `Species`, `DBH_in`, `Collection_Method` (the device or method that produced the *current* coordinates).

**Proposed schema additions (not yet approved):** `Orig_Latitude`, `Orig_Longitude` (Float), `Coord_Edit_Date` (Date), and a `Collection_Method` value `Imagery_Corrected` if the domain lacks an equivalent. Add them to `docs/SCHEMA.md` and `docs/data-dictionary.md` before using them.

</details>

<details>
<summary><strong>5. Basemap & Imagery Integration</strong></summary>

- **ESRI World Imagery** as the default basemap
- **Local aerial imagery**, where available, as a higher-resolution alternative
- Confirm alignment with the project's working projection (Section 3) before treating either as a reliable reference for placing or verifying points -- a basemap in the wrong projection will look plausible while being systematically offset; don't make your maps distracting whenever possible. 

</details>

<details>
<summary><strong>6. NDVI Analysis Workflow</strong></summary>

**Step 1 — Acquire imagery**

Multispectral or already-processed raster imagery covering the campus extent.

**Recommended source:** NAIP (National Agriculture Imagery Program) -- free, public domain, currently flown at roughly 0.6m resolution nationwide, currently used by this project. Available through USGS's The National Map (nationalmap.gov) or USDA's Geospatial Data Gateway (datagateway.nrcs.usda.gov). Worth knowing specifically for this step: NAIP ships as 4-band imagery -- Red, Green, Blue, and Near-Infrared -- required for NDVI analysis, if you choose to use that index. A standard RGB-only basemap like ESRI World Imagery doesn't carry a NIR band, so for NDVI specifically, NAIP is close to the only workable free option. If the campus's state or county GIS portal publishes its own orthoimagery, it's worth checking too -- some go sub-1ft, sharper than NAIP -- though they typically won't include the NIR band NAIP does.

**Step 2 — Calculate NDVI**
Formula: `NDVI = (NIR − Red) / (NIR + Red)`

This produces a per-pixel value from −1 to 1, where higher values indicate denser, healthier vegetation -- the basis for the color ramp in Step 3.

*(Note: NDVI (vegetation index) analysis is a supplementary technique for visualizing tree
canopy -- not tied to a specific objective listed within `overview.md`, and not a required deliverable
of any one of them. 
Each project is free to incorporate this workflow as it
sees fit.)*

**Step 3 — Raster processing**

- Clip the raster to the campus boundary (working from a smaller extent avoids processing imagery for areas the project has no use for)
    *If a boundary polygon doesn't already exist, digitize it once in ArcGIS Pro by tracing the campus perimeter over aerial imagery, save it as its own feature class, and reuse it for every future clip -- this is a one-time setup, not a per-analysis step. If the campus's county assessor or planning department already publishes parcel boundaries, importing and dissolving the relevant parcels is usually faster and more accurate than hand-tracing* (ADD TO THIS ONCE I RUN THE PROCESS)

-Reclassify values if a simplified category scheme (e.g., low/medium/high vegetation) is more useful than a continuous gradient for a given map
- Apply a color ramp: red → low vegetation, green → high vegetation

</details>

<details>
<summary><strong>7. NDVI Troubleshooting</strong></summary>

**Raster not displaying correctly**
- *Cause:* Incorrect pixel type.
- *Solution:* Convert to 8-bit unsigned or float raster.

**Not visible in web map**
- *Cause:* Unsupported raster format for web publishing.
- *Solution:* Publish as a Tile Layer rather than a standard raster layer.

**Error 24078 (Unsupported data source)**
- *Cause:* Raster isn't in a format ArcGIS Online/Portal supports for publishing.
- *Solution:* Convert to TIFF (or another supported raster format) and re-export before publishing.

</details>

<details>
<summary><strong>8. Web Map Publishing</strong></summary>

**Holding this section for now.** This work aligns with Objective 5 (Web Map & Visualization Stability), which `PROJECT_STATUS.md` currently lists as ⚪ Not started -- work is planned to begin **October 2026**. Rather than fill this section in ahead of that work actually happening, this section will be written up once that objective is underway, matching the project's own rule of not documenting work as done, or as a fixed procedure, before it's real.

</details>

<details>
<summary><strong>9. Layer Organization Best Practice</strong></summary>

Default layer order, top to bottom:

1. Tree Inventory
2. NDVI
3. Aerial Imagery (bottom)

This keeps the point layer -- the thing most map interactions are actually about -- visually on top, with contextual layers underneath rather than obscuring it. *Less distractions = a good map*

</details>

<details>
<summary><strong>10. Known Issues & Resolutions</strong></summary>

| Issue | Fix |
|---|---|
| NDVI appears monochrome | Adjust the symbology renderer |
| NDVI not showing in web map | Publish as a Tile Layer |
| Layer projection mismatch | Reproject using the `Project` tool (Section 3) |
| Unique ID Error (00374) | Enable "Allow assignment of unique numeric IDs" |

</details>

<details>
<summary><strong>11. Quality Control</strong></summary>

- Visually inspect all points against the basemap/imagery
- Symbolize by `Status` -- this makes QA issues visible at a glance rather than requiring a manual query, since every flagged record (`Uncertain_Location`, `Duplicate_Candidate`, `Needs_Verification`) is already carrying the information needed to color it distinctly
- Identify clusters, outliers, and missing areas -- clusters often indicate the duplicate-detection scenario in `gis/database_development_workflow.md` Section 3; outliers and gaps often indicate a `Status` this dataset hasn't caught yet

</details>

<details>
<summary><strong>12. References & Best Practices</strong></summary>

Same recommendation as the sibling database development workflow document: fold these into `docs/REFERENCES.md` rather than maintaining a second, disconnected list --

- ESRI Raster Analysis Documentation
- USGS NDVI Guidelines
- GIS Urban Forestry Workflows
- Remote Sensing Fundamentals

I can draft these as proper `REFERENCES.md` entries (with the "what it informed" line the file's format requires) once the NDVI scope question above is settled — it'll be easier to say what each reference actually informed once NDVI's place in the objectives is explicit.

</details>

---

## Summary

This workflow gets validated tabular data from a CSV into a real, editable feature class, keeps that feature class correctly projected and up to date, layers in vegetation analysis on top of it, and -- starting this October -- will extend into a published web map. Everything here assumes the schema, accuracy tiers, and governance rules already defined in `docs/SCHEMA.md`; this document is where those rules get executed inside ArcGIS Pro, not where they get redefined.