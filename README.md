# HPG Rangeland Audit Engine 🌍🐐

**Status:** Blueprint / Parked — Open-Source Rangeland & Holistic Planned Grazing (HPG) Audit Tool.  
**Goal:** A reusable PostGIS + Python/GEE pipeline that automatically audits grazing performance, climate anomalies, and terrain constraints for any Kenyan rangeland or conservancy using 100% open-source data.

---

## 📌 The Project Vision
An automated tool where any rangeland boundary (GeoJSON/Shapefile) and grazing start date yields a rigorous, rainfall-controlled audit report—explicitly separating management effects from natural weather variability.

### Target Model: Consulting First
- **Approach:** Standalone local processing delivering high-value audit reports for conservancies, trusts, and NGOs.
- **Why Open-Source?** No dependency on private farm data—runs entirely on public Kenyan datasets (CHIRPS, MODIS, SRTM, SoilGrids).

---

## 🏗️ Architecture & Data Pipeline

### 1. Open-Source Inputs
- **Climate & Weather:** CHIRPS rainfall totals, 1991–2020 normals, z-anomalies, dry-spell metrics.
- **Vegetation Dynamics:** MODIS NDVI, EVI (reduced bare-soil/aerosol bias), Sentinel-2 10m checks.
- **Water & Thermal:** MODIS Evapotranspiration (ET) & Land Surface Temperature (LST).
- **Terrain & Soil:** SRTM 30m DEM (Slope, Aspect, Topographic Wetness Index / TWI) + SoilGrids baseline.
- **Boundaries:** Open-source conservancy polygons and paddock configurations.

### 2. Processing Engine (PostgreSQL / PostGIS + Python / GEE)
- Dynamic geometry ingestion and auto-reprojection to local UTM (`EPSG:32636` / `EPSG:32737`).
- **Rain-Use Efficiency (RUE):** Normalized vegetation response per unit rainfall (NDVI/EVI per mm rain).
- **BACI Framework:** Before-After-Control-Impact comparisons (managing vs. non-managing zones).
- **Temporal Quality Guard:** Automatic detection and handling of missing climate/sensor windows.

### 3. Actionable Outputs
- 📄 **2-Page PDF Audit Scorecard:** Executive summary, pre/post HPG rates of change, and statistical verdicts.
- 🗺️ **Paddock & Buffer Recovery Map:** Classified recovery anomalies, slope hazards, and drought-reserve buffers.
- 📈 **Multi-Factor Time-Series Trend Charts:** Monthly rainfall vs. normal, NDVI, EVI, ET, and LST.
- 📋 **Proof-Gap Checklist:** Clear distinction between satellite-proven indicators and required ground-truth field tests (Soil Organic Carbon, infiltration rate, compaction, botanical species composition).

---

## 🛠️ v1 Solo Roadmap
- [ ] Initialize Python environment (`pip install geopandas shapely sqlalchemy psycopg2 rasterio earthengine-api fpdf matplotlib`)
- [ ] Implement `(paddock_geojson, start_date)` CLI/function parameterization
- [ ] Set up GEE / API automation for multi-sensor time series (CHIRPS + MODIS NDVI, EVI, ET, LST)
- [ ] Build PostGIS terrain pipeline (Slope, Aspect, TWI) from SRTM
- [ ] Write RUE and BACI normalization algorithms
- [ ] Create automated report generator (PDF & matplotlib outputs)
