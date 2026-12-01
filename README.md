# QGIS Desktop GIS Projects

**Student:** Irene Dickinson
**Course:** GIST 604B – Open Source GIS
**Module:** [Module 2 – QGIS Desktop GIS]
**University of Arizona**

## Project Description
This project shows core desktop GIS skills in QGIS, built by working through ten tutorials from QGIS Tutorials and Tips. The work covers map composition, coordinate reference systems, attribute editing and queries, data import, vector and raster styling, terrain analysis, and attribute and spatial joins. Each tutorial has a saved QGIS project file and an exported map screenshot.

## Tools and Technologies
- **QGIS** 4.2.3 "Belém do Pará" (no plugins)
- **GDAL** (Clip Raster by Extent, hillshade, contours via the Processing Toolbox)
- **USGS EarthExplorer** (GMTED2010 elevation data)
- **Google Earth** (viewing exported KML)
- Windows 10 Home

## What I Did
- Built map projects from scratch and designed print layouts with a title, legend, scale bar, and north arrow
- Managed coordinate reference systems, including on-the-fly reprojection and saving layers to a new projection
- Queried and edited data with the attribute table, expressions, and the Field Calculator
- Imported CSV and spreadsheet data and created point layers from coordinate columns
- Symbolized vector data (single, categorized, graduated, labels) and raster data (singleband pseudocolor, hillshade)
- Performed attribute table joins, spatial joins, and spatial queries based on geometric relationships
- Downloaded GMTED2010 elevation data, clipped it to an area of interest, generated hillshade and contour lines, smoothed the contours, and exported them to KML for Google Earth

## Completed Tutorials
| # | Tutorial |
|---|----------|
| 1 | [Making a Map](https://www.qgistutorials.com/en/docs/3/making_a_map.html) |
| 2 | [Working With Projections](https://www.qgistutorials.com/en/docs/3/working_with_projections.html) |
| 3 | [Working With Attributes](https://www.qgistutorials.com/en/docs/3/working_with_attributes.html) |
| 4 | [Importing Spreadsheets or CSV Files](https://www.qgistutorials.com/en/docs/3/importing_spreadsheets_csv.html) |
| 5 | [Basic Vector Styling](https://www.qgistutorials.com/en/docs/3/basic_vector_styling.html) |
| 6 | [Basic Raster Styling and Analysis](https://www.qgistutorials.com/en/docs/3/raster_styling_and_analysis.html) |
| 7 | [Performing Table Joins](https://www.qgistutorials.com/en/docs/3/performing_table_joins.html) |
| 8 | [Performing Spatial Joins](https://www.qgistutorials.com/en/docs/3/performing_spatial_joins.html) |
| 9 | [Performing Spatial Queries](https://www.qgistutorials.com/en/docs/3/performing_spatial_queries.html) |
| 10 | [Working With Terrain](https://www.qgistutorials.com/en/docs/3/working_with_terrain.html) |

## How to View / Run
- **View the maps:** open the `Outputs/` folder and click any `.png` to see the finished map in your browser.
- **Open the projects:** install [QGIS](https://qgis.org) (version 4.2 or later recommended), clone or download this repository, and open any `.qgz` file in `Projects/`.

## Repository Structure
- `Projects/` – QGIS project files (`.qgz`), one per tutorial
- `Outputs/` – exported map screenshots (`.png`), one per tutorial
- `README.md` – project documentation

## Reflection
These tutorials made the difference between attribute joins and spatial joins much clearer to me. An attribute join links a layer to a table through a shared field, while a spatial join connects features by location, and seeing both results in the attribute table made that concrete. The main challenge was that my QGIS version didn't always match the tutorials, so some menus, tool names, and dialogs had moved. Searching the Processing Toolbox to find them taught me to understand what each tool does rather than following instructions click by click. The terrain analysis skills will be especially useful for my interest in conservation-related GIS.
