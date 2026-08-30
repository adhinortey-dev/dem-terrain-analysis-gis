# DEM Terrain Analysis GIS

This repository presents a GIS terrain/raster analysis project prepared from University of Twente coursework. The project demonstrates working with DEM/raster data, study-area clipping, vector boundary layers, point layers, raster extraction, and map-output interpretation.

The public GitHub version includes selected processed raster outputs, lightweight vector layers, and PNG previews. The large source DEM and GIS project cache folders are excluded to keep the repository compact and reviewable.

## Project Objective

Use DEM and raster-processing tools to extract and prepare terrain-related surfaces for a selected study area, then document the outputs in a reproducible GIS portfolio format.

## Repository Structure

```text
.
|-- data/
|   |-- boundary/
|   |-- health_facilities/
|   `-- processed_rasters/
|-- docs/
|   |-- data_notes.md
|   |-- methodology.md
|   `-- results_interpretation.md
|-- figures/
|   |-- point_extraction_preview.png
|   |-- tenure_surface_preview.png
|   `-- terrain_output_preview.png
`-- README.md
```

## Key Outputs

### Final Terrain Raster Output

![Final terrain raster output](figures/terrain_output_preview.png)

This preview shows the processed raster surface clipped to the study area. It demonstrates raster extraction and preparation from a larger elevation/terrain dataset.

### Tenure Raster Overlay Surface

![Tenure raster overlay surface](figures/tenure_surface_preview.png)

This output represents a rasterized overlay surface used for GIS interpretation. It shows how raster products can be prepared for integration with land, settlement, or planning-related analysis.

### Point-Based Raster Extraction

![Point-based raster extraction](figures/point_extraction_preview.png)

This output shows a raster extraction generated from point-based or feature-based GIS processing. It supports interpretation of how vector and raster layers can be combined in GIS workflows.

## Data Included

- Study boundary shapefile
- Health facility point shapefile
- Selected processed raster outputs
- PNG previews of selected raster outputs

## Data Excluded

The large source DEM `gt30w020n40 (1).tif`, raster overviews, ArcGIS project folders, geodatabase caches, lock files, and temporary processing outputs are excluded from the public repository.

## Method Summary

1. Loaded source DEM/raster data.
2. Prepared a study boundary layer.
3. Clipped raster surfaces to the study area.
4. Integrated point/vector layers with raster outputs.
5. Exported processed raster products.
6. Created public-facing preview figures for GitHub documentation.

## Skills Demonstrated

- DEM/raster processing
- Terrain data preparation
- Raster clipping
- Vector-raster integration
- GIS data management
- Study-area extraction
- ArcGIS/QGIS workflow organization
- Spatial analysis documentation

## Reproducibility Note

The repository contains processed outputs and lightweight vector data, but not the full original DEM source file. Exact reproduction would require the original DEM and the GIS processing environment used to generate the derived rasters.
