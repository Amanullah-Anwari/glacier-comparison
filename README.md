# Glaciers Through Time — Afghanistan, 1990–2020

An interactive web GIS app for comparing Afghanistan’s glacier outlines
from 1990 and 2020 and finding Landsat imagery for further investigation.

**[Open the live app](https://amanullah-anwari.github.io/glacier-comparison/)**

Developed by **Amanullah Anwari** for GEOG 6685: GIS and Internet
Applications at Western Michigan University.

## Features

- **Swipe comparison:** Drag a divider to compare 1990 glacier outlines
  on the left with 2020 outlines on the right.
- **Glacier highlighting:** Hover over a glacier to highlight it and
  display its year, glacier ID, and area in square kilometers.
- **Landsat imagery search:** Click a glacier to find August–September
  imagery from its outline year, with less than 10% scene cloud cover.
- **Basemap Gallery:** Switch between the original topographic basemap,
  satellite imagery, and a light gray basemap.
- **Navigation:** Use Home to return to the starting view and Zoom to
  explore individual glaciers.
- **App information:** Open the information panel for instructions
  and credits.

## How to use

1. Open the live app.
2. Zoom to a glacier or area of interest.
3. Drag the divider across the same location to compare the two years.
4. Hover over a glacier to view its attributes.
5. Click a glacier to search for matching Landsat images.
6. If the new tab is blocked, use the EarthExplorer link displayed
   on the map.

If no images meet the search criteria, the app displays a message.

## How the imagery search works

The app uses the selected glacier’s stored latitude and longitude to
query the Microsoft Planetary Computer STAC catalog for Landsat
Collection 2 Level-2 scenes.

The search uses:

| Glacier outline year | Acquisition dates | Satellites | Scene cloud cover |
| --- | --- | --- | --- |
| 1990 | August 1–September 30, 1990 | Landsat 4 and 5 | Less than 10% |
| 2020 | August 1–September 30, 2020 | Landsat 8 | Less than 10% |

The app checks the returned dates, satellite, and cloud-cover values,
then passes the matching scene identifiers to USGS EarthExplorer.
Filtering therefore takes place before EarthExplorer opens.

## Original Esri samples

The app adapts the following ArcGIS Maps SDK for JavaScript samples:

- [Swipe component](https://developers.arcgis.com/javascript/latest/sample-code/swipe/)
  — adapted to compare the two glacier layers.
- [Access features with hitTest](https://developers.arcgis.com/javascript/latest/sample-code/map-component-hittest/)
  — adapted to identify glaciers under the pointer and respond to clicks.

Additional reference:

- [Expand component](https://developers.arcgis.com/javascript/latest/sample-code/widgets-expand/)
  — used as a reference for collapsible map tools and information.

The app uses modern ArcGIS web components, including Swipe, Basemap
Gallery, Home, Zoom, and Expand. Mouse interactions are handled with
`arcgisViewPointerMove` and `arcgisViewClick`.

## Run locally

The application’s HTML, CSS, and JavaScript are contained in
[index.html](index.html). No build step is required.

1. Download or clone this repository.
2. Open a terminal in the repository folder.
3. With Python 3 installed, run:

   ```bash
   python -m http.server 8000
   ```

4. Open <http://localhost:8000/> in your browser.

An internet connection is required to load the ArcGIS SDK, map layers,
basemaps, and imagery catalog.

For sharing with other people, use the live app link.
A `localhost` address points to the computer opening it.

## Data and interpretation

- [Source ArcGIS Online web map](https://www.arcgis.com/home/item.html?id=c8a4410fd93045c89e04293cff62e235)
- [Microsoft Planetary Computer](https://planetarycomputer.microsoft.com/)
- [USGS EarthExplorer](https://earthexplorer.usgs.gov/)

The comparison years describe the glacier outlines. Background imagery
does not necessarily represent 1990 or 2020.

Hover information describes the selected feature in one year. The app
does not automatically match glacier records across years or calculate
individual glacier area change.

Cloud cover describes the entire Landsat scene. Inspect the imagery to
confirm that the glacier itself is clear. The imagery search uses a
stored point location, rather than the full glacier polygon.

## Credits

- **Glacier data:** International Centre for Integrated Mountain
  Development (ICIMOD). Glacier datasets were obtained through
  [ICIMOD’s Regional Database System](https://rds.icimod.org/).
- **Web map preparation and app development:** Amanullah Anwari.
- **Mapping tools:** Esri ArcGIS Maps SDK for JavaScript.
- **Landsat imagery catalog:** Microsoft Planetary Computer.
- **Landsat imagery access:** USGS EarthExplorer.

The original glacier data are credited to ICIMOD. Data preparation,
visualization, and application development were undertaken for this
project. Data and imagery remain subject to their original licensing
and attribution requirements.
