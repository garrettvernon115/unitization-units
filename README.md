# Ohio Unitization & Drilling Units

A live, browser-based viewer for Ohio oil & gas unitization boundaries and horizontal drilling units that reads directly from the state's public ArcGIS feature service and presents the data as both an interactive map and a sortable data table.

## Overview

Ohio Unitization & Drilling Units is a static web application for exploring oil & gas **Marcellus** and **Utica/Point Pleasant** unitizations and horizontal drilling units ordered by the Chief of the Ohio Department of Natural Resources (ODNR), Division of Oil & Gas Resources Management.

The app queries ODNR's public ArcGIS feature service at runtime, so it always reflects the latest published data (updated daily). It ships as two complementary views: an interactive Leaflet map color-coded by status, and an ArcGIS-style data table with sorting, filtering, column visibility, and CSV export. Because everything runs client-side, there is no backend, database, or build step to maintain.

## Key Features

- Live data pulled directly from ODNR's public ArcGIS feature service (always current)
- Interactive map of unitizations color-coded by status (Effective / Pending / Chief's Order Issued)
- Horizontal drilling units as a toggleable map layer
- Server-side filtering by formation, status, company, and text search on unit name / order number
- Live statistics with bar charts (by status, formation, top companies) and total acreage that react to active filters
- Spatial join — each unitization popup reports how many drilling units fall inside it
- Place search (county, city, or address) that zooms the map to a location
- Sortable, searchable, spreadsheet-style data table with column visibility controls
- CSV and GeoJSON export of the current filtered selection
- Switchable street and satellite basemaps
- Responsive layout with cross-linked map and table views

## Demo

**Live Site:** https://garrettvernon115.github.io/Ohio-Unitization-Drilling-Units/

**Portfolio:** [GarrettV.com](https://garrettv.com)

## Project Status

Actively maintained, with ongoing work on interface refinement and additional data views.

## Highlights

- Built a zero-backend, always-current GIS viewer that reads Ohio ODNR oil & gas data live from a public ArcGIS feature service, deployed as a static site on GitHub Pages.
- Implemented an interactive Leaflet / Esri Leaflet map with status-based styling, toggleable layers, and switchable street/satellite basemaps.
- Engineered server-side filtering and group-by statistics queries against the ArcGIS REST API so charts, counts, and exports all stay in sync with the active filter set.
- Added a spatial join that counts drilling units intersecting each unitization boundary on demand.
- Designed an ArcGIS-style data table with client-side sorting, full-text filtering, column visibility, and one-click CSV export.
- Implemented CSV and GeoJSON export with automatic pagination to retrieve the full filtered dataset.
- Integrated keyless place/county geocoding via OpenStreetMap Nominatim to zoom the map to any Ohio location.

## Architecture

Ohio Unitization & Drilling Units is a fully client-side static application:

- **Entry point:** `index.html` — the sortable data table (site front page)
- **Map view:** `unitization-map.html` — the interactive Leaflet map
- **Data source:** ODNR public ArcGIS feature service, queried at runtime from the browser
- **Mapping:** Leaflet for rendering, Esri Leaflet for ArcGIS feature service integration
- **Geocoding:** OpenStreetMap Nominatim (keyless)
- **Deployment:** GitHub Pages, automatically published from the `main` branch

There is no server, database, or build step — the browser talks directly to the public services over HTTPS.

## Tech Stack

### Frontend
- HTML5
- CSS3
- Vanilla JavaScript (ES6+)

### Mapping & Geospatial
- Leaflet
- Esri Leaflet
- ArcGIS REST API (query, statistics, GeoJSON export)

### Data & Integrations
- ODNR Unitization Drilling Units (public ArcGIS feature service)
- OpenStreetMap Nominatim (place/county geocoding)

### Cloud & Infrastructure
- GitHub Pages
- Git

## Data Source

Boundaries of oil and gas Marcellus and Utica/Point Pleasant formation unitizations and horizontal drilling units in Ohio, ordered by the Chief of ODNR's Division of Oil & Gas Resources Management.

- **Source item:** [ODNR Unitization Drilling Units](https://www.arcgis.com/home/item.html?id=074759c8eb1c4327908b3484644fb860)
- **Service:** `https://services5.arcgis.com/ajRlmtxbNBjZggOT/arcgis/rest/services/Unitization_DrillingUnits_AGOL_Hosted/FeatureServer`

This application is read-only — it displays the live published data and never modifies it.

## Running Locally

### Clone Repository

```bash
git clone https://github.com/garrettvernon115/Ohio-Unitization-Drilling-Units.git
cd Ohio-Unitization-Drilling-Units
```

### Open Directly

The site is fully static, so you can simply open `index.html` in any modern browser.

### Or Serve Locally

Some browsers restrict certain requests on `file://` URLs, so serving over HTTP is recommended:

```bash
# Python 3
python -m http.server 8000
```

Then open the application at http://localhost:8000

> An internet connection is required, since the app fetches live data from the ODNR ArcGIS service and loads the mapping libraries from a CDN.
