# Data Notes

This repository includes selected lightweight outputs from the DEM/terrain analysis workflow.

## Included Data

### `data/boundary/`

Study boundary shapefile components used to define the area of interest.

### `data/health_facilities/`

Health facility point shapefile components used as a supporting vector layer.

### `data/processed_rasters/`

Selected processed raster outputs exported from the GIS workflow.

## Excluded Data

The following files are intentionally excluded:

- large source DEM raster,
- raster overview files,
- ArcGIS project folders,
- file geodatabase cache folders,
- lock files,
- temporary processing outputs,
- duplicate intermediate files.

## Reason for Exclusion

The excluded source DEM and GIS cache files are large and not necessary for understanding the portfolio project. The included processed rasters, vector layers, and figures are enough to show the workflow and result.

## Opening the Data

The shapefiles can be opened in QGIS or ArcGIS Pro. The processed `.tif` raster files can also be opened in desktop GIS software for inspection.
