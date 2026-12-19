# Prediction Modeling of Urban Tree Damage — Tampa, FL

## Project Overview
This project uses a spatial Random Forest predictive modeling workflow in **ArcGIS Pro** to evaluate and map hurricane wind-related urban tree damage across Tampa, Florida. By integrating meteorological wind estimates, urban infrastructure, land cover, and soil characteristics onto a uniform hexagon tessellation grid, the model identifies high-risk vulnerability corridors and peak damage hotspots in neighborhoods such as **South Seminole Heights**, **V.M. Ybor**, and **Hyde Park**.

---

## Methodology & Spatial Workflow
* **Spatial Aggregation:** Generated a regular hexagon tessellation across the Tampa study area to standardize spatial units and minimize boundary bias.
* **Predictor Variable Engineering:** Extracted and summarized multi-source environmental and built-environment variables per hexagon using zonal statistics, Euclidean distance, and spatial joins:
  * **Meteorological & Storm Factors:** FEMA hurricane wind gust interpolations (**70–80 MPH** contours) and Euclidean distance to Hurricane Irma's storm track.
  * **Urban Form & Canopy:** Building footprints, impervious surface percentages, and 30m C-CAP dasymetric urban tree canopy layers.
  * **Edaphic Factors:** USDA SSURGO soil drainage and root-zone characteristics.
* **Spatial Autocorrelation & Hot Spot Analysis:** Evaluated spatial clustering and model residuals using **Global Moran's I** and **Getis-Ord Gi\*** hot spot analysis to verify statistically significant damage clusters.
* **Predictive Modeling:** Trained and validated a Forest-based Classification and Regression (**Random Forest**) model in ArcGIS Pro to predict tree damage counts per hexagon and assess variable importance.

---

## Key Findings
* **Peak Damage Hotspots:** Statistically significant clusters of elevated tree damage were concentrated in older, heavily canopied residential neighborhoods including **South Seminole Heights**, **V.M. Ybor**, and **Hyde Park**.
* **Primary Drivers:** Wind gust intensity, local canopy density, and proximity to impervious urban edges emerged as key spatial predictors of storm-related tree failure.

---

## Data Sources
* **Meteorological & Storm Data:** FEMA Wind Gust Data & NOAA National Hurricane Center (Hurricane Irma Best Track)
* **Land Cover & Canopy:** NOAA Coastal Change Analysis Program (C-CAP 30m Land Cover)
* **Soils:** USDA NRCS Soil Survey Geographic Database (SSURGO)
* **Infrastructure & Boundaries:** City of Tampa / Hillsborough County GIS Open Data (Building Footprints, Street Centerlines, Hydrology)

---

## Cartographic Outputs & Diagnostics

### 1. Random Forest Predicted Tree Damage (Hexagon Tessellation)
![Tampa Random Forest Hexagon Map](<Tree_Damage.png>)

### 2. V.M. Ybor Neighborhood Detail & Hotspot Analysis
![V.M. Ybor Tree Damage Map](<V.M. Ybor.png>)

### 3. Model Residual Diagnostics (Normal Q-Q Plot)
![Random Forest Residual Diagnostics](<Normal Q - Q Plot of Standardized Residuals.png>)

---

## Tools & Skills Applied
**ArcGIS Pro** • **Random Forest Modeling** • **Getis-Ord Gi Hot Spot Analysis** • **Global Moran's I** • **Hexagon Tessellation** • **Dasymetric Mapping** • **Zonal Statistics** • **Cartography & Geovisualization**
