# Methodology

This project follows a standard GIS raster-processing workflow for preparing DEM/terrain-related outputs for a selected study area.

## Workflow

1. Load the source DEM/raster dataset.
2. Prepare the study boundary polygon.
3. Use the boundary layer to clip or extract the raster to the area of interest.
4. Prepare supporting vector layers such as health-facility points.
5. Generate derived raster outputs for analysis and interpretation.
6. Export selected processed raster files.
7. Convert selected outputs into PNG preview figures for GitHub documentation.

## GIS Logic

The main analytical idea is to reduce a large raster dataset to a meaningful local study area. This makes the raster easier to interpret and allows it to be combined with vector layers such as boundaries and point features.

The processed outputs show the result of clipping, extracting, and preparing raster surfaces for further GIS analysis.

## Tools

The original project files indicate use of desktop GIS workflows, including ArcGIS/QGIS-style project and raster outputs.

## Limitations

- The full source DEM is not included because it is large.
- Some outputs are intermediate raster masks or clipped surfaces rather than final cartographic products.
- Exact reproduction requires the original source DEM and desktop GIS environment.
