# GIS Workstation — Folder Structure & Data Location

## What's actually in this `gis/` folder (and why)

This folder holds the **lightweight, versionable** parts of the ArcGIS Pro project: layer style files and the documentation for running the workflow. It does **not** hold the actual vector or raster data (feature classes, imagery, the working file geodatabase & shapefiles). That data is binary, often large, and actively edited in ArcGIS Pro or within the GIS workspace -- a poor fit for git regardless of repo visibility. See `docs/SCHEMA.md`'s Data Governance Rules for the underlying principle: spatial edits happen in the GIS environment, not in git-tracked raw files.

```
gis/
  project/                         ← .lyrx layer/style files (and optional dated .aprx milestone copies)
  database_development_workflow.md ← Excel-to-GIS staging, cleaning, reconciliation process
  arcgis_pro_workflow.md           ← ArcGIS Pro procedure: workspace setup, import, projection, NDVI, web map
  data_integration_checklist.md    ← step-by-step reconciliation checklist for each new field collection
  README.md                        ← this file
```

**About `project/` and the `.gitkeep` file:** git does not track empty folders. `.gitkeep` is an empty placeholder file that makes the empty `project/` folder exist in the repo. It can be deleted once a real file is added there (optional).

**What belongs in `project/`:**

- **`.lyrx` files: yes.** These are small, reusable layer-style files (for example, the color scheme for `Status`) that a future user can load into their own project.
- **`.aprx` project file: optional, milestone copies only.** Git can store it but can't show meaningful line-by-line changes, and it records local file paths. Add one only at a milestone, with a dated name, and only after the standard workspace path below is in use.
- **Never:** `.gdb` folders, rasters, `.zip` archives, or CSV data (see "Why the data isn't just committed to git anyway," below).

## Where the real data lives

The project uses **one standard workspace path on every computer**, so ArcGIS Pro's data links keep working: `C:\GIS\TreeInventory\`. Setup steps are in `gis/arcgis_pro_workflow.md`, Section 0.

| Item | Working copy (edit here) | Archive / handoff copy |
|---|---|---|
| Original field exports (Excel, CSV) | `C:\GIS\TreeInventory\01_raw` (read-only, never edited) | Drive: `[Drive archive folder link -- TBD]` |
| Cleaned input tables (legacy data, new batches, coordinate corrections) + change logs | `C:\GIS\TreeInventory\02_clean` | Drive |
| ArcGIS Pro project, working file geodatabase (`TreeInventory.gdb`), toolbox | `C:\GIS\TreeInventory\03_gis` | Drive: **dated `.zip` snapshot only** |
| Exports from the GIS: `tree_inventory_YYYY-MM-DD.csv`, flagged-point tables, map images | `C:\GIS\TreeInventory\04_exports` | Drive. Public-tier files are reviewed, then copied to `data/exports/` |
| Screenshots | `C:\GIS\TreeInventory\05_screenshots` | Drive |
| Base imagery / raster layers | *TBD -- decide when the NDVI step is run (NAIP can be re-downloaded, so it may not need archiving)* | -- |
| Building footprints / boundary polygons | *TBD -- likely a feature class inside `TreeInventory.gdb`* | included in the `03_gis` snapshot |

**Rules**

## Which copy is authoritative?

Once data is loaded into the GIS, **the WGS 84 feature class inside `TreeInventory.gdb`** is the single source of truth. Point locations and attributes are corrected there, and only there (procedure: `gis/arcgis_pro_workflow.md`, Section 4).

| Item | Role | Edited by hand? |
|---|---|---|
| Original exports and legacy mastersheet (`01_raw`) | Frozen record of what was received | Never |
| Cleaned tables (`02_clean`) | Inputs loaded into, or applied to, the feature class | Only during cleaning, before ArcGIS Pro |
| WGS 84 feature class (`03_gis\TreeInventory.gdb`) | **Authoritative dataset** | Yes, in ArcGIS Pro only |
| UTM Zone 11N copy | Generated from the feature class for distance-based QA | Never |
| CSV/Excel datasheet (`04_exports`, later `data/exports/`) | The official *published* datasheet, labeled with its export date | Never. Fix the feature class and re-export |
| Drive zip snapshot | Backup of the authoritative data | Never |

1. A spreadsheet is "official" because it was generated from the feature class on a stated date, not because someone edited it. Put the export date in the file name (for example `TreeInventory_datasheet_2026-11-12.csv`).
2. Spreadsheets sent back by other people (for example Facilities) are a new input batch (`01_raw` → `02_clean` → `gis/data_integration_checklist.md`). They never replace the feature class.
3. Public-tier exports leave out the `Notes` field, which can contain surveyor names (`docs/data-dictionary.md`).
4. Take a snapshot (method above) after every session that changes point locations, and at least weekly during active work.

#### FLAG FOR REMOVEL BELOW

1. **Work locally, archive to Drive.** Never point Google Drive (or OneDrive, or Dropbox) sync at `C:\GIS\TreeInventory\`, and never work from a synced copy of the geodatabase. Esri's support guidance describes locking and corruption problems when ArcGIS Pro works inside cloud-synced folders, and recommends zipping file geodatabases before uploading them ([source](https://support.esri.com/en/technical-article/000025605)). Esri's newer documentation supports OneDrive only with administrator-enabled "protected access," which requires ArcGIS Pro 3.8 or later ([source](https://doc.esri.com/en/arcgis-pro/latest/get-started/use-arcgis-pro-with-onedrive.html)). See `docs/REFERENCES.md`.
2. **Snapshot method:** close ArcGIS Pro → right-click the `03_gis` folder → **Send to → Compressed (zipped) folder** → rename `TreeInventory_03_gis_YYYY-MM-DD.zip` → upload to the Drive archive folder.
3. **Restore on a new computer:** download the zip, extract it to `C:\GIS\TreeInventory\03_gis`, open the `.aprx`.
4. **Privacy:** raw data includes the `Notes` field, which can carry surveyor names (see `docs/data-dictionary.md`). Share the Drive archive folder with named project members only, not "anyone with the link."

## Which copy is authoritative?

The **WGS 84 feature class in `TreeInventory.gdb`** is the single source of truth once data is loaded. Locations and attributes are corrected there only (`gis/arcgis_pro_workflow.md`, Section 4).

| Item | Role | Edited by hand? |
|---|---|---|
| `01_raw` originals and legacy mastersheet | Frozen record of what was received | Never |
| `02_clean` tables | Inputs loaded into, or applied to, the feature class | Only during cleaning, before Pro |
| Feature class (`03_gis`) | **Authoritative dataset** | In ArcGIS Pro only |
| UTM Zone 11N copy | Generated from the feature class for QA | Never |
| Export in `04_exports` (later `data/exports/`) | The published datasheet | Never; fix the feature class and re-export |

1. A spreadsheet is "official" because it was generated from the feature class on a stated date, not because someone edited it.
2. Spreadsheets sent back by others (for example Facilities) are a new input batch (`gis/data_integration_checklist.md`); they never replace the feature class.
3. Public exports leave out `Notes`, which can contain surveyor names (`docs/data-dictionary.md`).
4. Take a zip snapshot after every session that changes point locations.

## Reconnecting data sources on a new machine

When you open an `.aprx` on a different computer than the one it was authored on, ArcGIS Pro may show broken data source links (a common issue when a project references absolute paths). Using the standard path above avoids this in most cases. If it still happens:

1. In the **Contents** pane, a layer with a broken source shows a red exclamation mark.
2. Right-click the layer → **Properties** → **Source** tab → **Set Data Source**, and browse to the current location of the data (listed above).
3. Repeat for each broken layer. *(Menu names can vary slightly between ArcGIS Pro versions -- confirm on your version the first time you need this, and update this section with what you see.)*
4. Create the workspace folder directly on a local drive such as `C:\GIS\TreeInventory\`, **not** on Desktop or Documents, which may be redirected to OneDrive on managed computers.
5. If this happens often across the team, consider referencing data via a mapped network drive letter or UNC path that's consistent for everyone (one that is not synchronized with OneDrive), or migrate fully to ArcGIS Online/Portal item references instead of local file paths.

## Why the data isn't just committed to git anyway

GitHub hard-blocks individual files over 100MB and recommends repos stay under ~1GB
for performance -- file geodatabases and raster basemaps exceed past both routinely. Git
also can't meaningfully diff binary GIS formats, so version history on them wouldn't be
useful even if size weren't an issue. Git LFS exists for large files, but its free-tier
quota (about 1GB/month storage and bandwidth) is easily exhausted by GIS data at this
project's scale -- an institutional server or ArcGIS Online/Portal is the better home
either way.