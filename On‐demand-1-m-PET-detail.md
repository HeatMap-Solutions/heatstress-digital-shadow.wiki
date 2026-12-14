## Why we built this

Following feedback on map resolution, we explored whether we could start with a 2 m heat-stress map and calculate finer detail only where users request it.

In the existing Zeeland workflow, we calculate the PET map at 1 m upfront. Zooming shows a closer view of those existing values. With the new feature, zooming works as before, and users can request a new calculation at 1 m for a place they choose.

Over the same area, a 2 m grid has one quarter as many cells as a 1 m grid. This reduces the amount of raster data we process upfront. The actual time saved depends on the calculation and how much of the map users later refine.

**Status:** We implemented the feature and tested it with real Middelburg PET inputs and two demo place boundaries. Preparing the Zeeland place boundary file and testing the feature with the full Zeeland inputs are the remaining steps.

[Feature branch](https://github.com/HeatMap-Solutions/heatstress-digital-shadow/tree/feature/on-demand-multi-resolution)

## How to use it

1. Open **Overlay Layers → Map resolution**.
2. Search for a place and select a result. The app outlines the tiles that cover it so you can see which area will be recalculated. Previewing a place does not start a PET calculation.
3. Click **Calculate at 1 m**. The map updates in the same session when the new result is ready.
4. Refine another place if needed. Earlier refinements stay visible, and the app can reuse tiles shared by both selections.

The map displays valid 1 m values wherever they are available. Unselected areas stay at 2 m, and the 2 m map fills gaps where the 1 m result has missing data. Users can still add and remove trees on the mixed-resolution map.

## How does the app find a place if the tiles have no names?

The app searches a **place boundary file**. Each record has a display name, a unique `place_id`, and a polygon showing the outline of that place. For example, searching `vliss` can find `Vlissingen` if the file contains that record. Search supports partial matches and ignores case and accents.

After the user selects a place, the server looks up its boundary using the `place_id`. It compares that boundary with the tile footprints recorded in the 2 m run’s `report.json`. Both use **RD New (EPSG:28992)**. A tile is selected if it overlaps the place by area. Touching only at an edge or corner does not count. The app processes whole tiles, so the preview can extend beyond the place boundary.

| Input | What it provides |
|---|---|
| Place boundary file | Place names and outlines for search and selection |
| 2 m baseline report | The IDs, sizes, and locations of the tiles available for refinement |
| Zeeland province boundary | The area covered by the inherited Zeeland generator |

The **Map resolution** search reads the configured file locally. The magnifying glass in the map toolbar is a separate control.

### What we used in Middelburg

We created two demo shapes in `data/middelburg-place-demo/places.geojson`. **Middelburg Álpha** overlaps one tile. **Middelburg Beta** overlaps two, including Álpha’s tile. This let us test search, preview, and reuse when two selections share a tile. The boundaries are demo data. The PET results were calculated from real Middelburg inputs.

## What happens when we calculate at 1 m?

The server looks up the selected tiles again and checks whether any already have a valid 1 m result from the same calculation inputs. It uses the existing PET generator for the missing tiles. The generator calculates PET from the source data with a margin around each tile, then crops the result to the original tile footprint so it lines up with the baseline.

Once the requested tiles are ready, the app publishes the updated map for the current session. If the calculation fails, the last working map stays visible.

Tree edits reuse the existing calculation on each affected tile at its own resolution. A tree can affect both sides of a 1 m / 2 m boundary, so each side updates using its matching inputs. If an area with saved tree edits is later refined, those edits are reapplied at the new resolution. If saving fails, the app shows an error beside **Save** and keeps the draft available for retry.

## What we added and what we reused

We created `feature/on-demand-multi-resolution` from `development` and merged `fix/tiles-refactor-code` into the feature branch. We reused the team’s tile grid, PET generator, and tree calculations.

| Main files | What we added or changed |
|---|---|
| `PetPlaceSelector.tsx`, `usePetResolution.ts` | Place search, tile preview, and the request to calculate at 1 m |
| `pet_places.py` | Matching place boundaries to the overlapping tiles in the published baseline |
| `pet_map_service.py` | Support for using local Middelburg inputs with the existing generator |
| `pet_refinement.py`, `pet_publication.py` | On-demand tile generation, reuse of completed tiles, and publication of the mixed-resolution map for the current session |
| `WMSOverlayLayer.tsx` | Refreshing the displayed PET layer when the updated map is ready |
| `mixed_pet_edits.py` | Running tree-edit calculations at each affected tile’s resolution |
| `useUserObjectsLayer.ts`, `App.tsx` | Showing tree-save errors and allowing the same draft to be retried |

## What we need to do for the full Zeeland setup

### 1. Download the Zeeland place boundary file

Download [`places.gpkg`](https://myhz.sharepoint.com/:u:/r/teams/SE5-Complexproject/Shared%20Documents/General/places.gpkg?d=w59603683feb2445aad2b3c3cccf54a2e&csf=1&web=1&e=32n6bM) from the team’s SharePoint and save it at `data/zeeland/places.gpkg` in your local project. The layer is named `places`.

The file contains the official names and boundaries of 127 places in Zeeland, including Vlissingen and Middelburg. When a user selects a place, the app uses its boundary to find the overlapping PET tiles.
**Where the file came from.** We downloaded the official place boundaries from [Kadaster’s BAG `woonplaats` dataset on PDOK](https://api.pdok.nl/kadaster/bag/ogc/v2/collections/woonplaats?f=html&lang=nl) and filtered them to Zeeland. We kept each place’s official ID, name, and boundary, then used GDAL (`ogr2ogr`) to export them as `places.gpkg` in RD New (EPSG:28992). The file contains 127 places. It is already prepared, so the team can download it and use it directly.

### 2. Connect the file to the native 2 m Zeeland baseline

Use the machine that already has the full Zeeland calculation inputs. If it has a complete native 2 m run, we can reuse that run. If it only has the old 1 m map, generate a native 2 m baseline using the existing generator and the Zeeland inputs.

Keep the baseline’s `pet.vrt`, `report.json`, tile files and intermediate rasters together. The baseline report supplies the tile footprints for preview. The full model inputs are used when the app needs to calculate missing 1 m tiles. The PET stylesheet and scenario wind grid are also needed for the complete setup and tree-edit test.

From the repository root, configure the paths below. The `/data` paths are inside the QGIS container.

```sh
export PET_PLACES_DATASET=zeeland
export PET_ZEELAND_PLACES=/data/zeeland/places.gpkg
export PET_ZEELAND_PLACES_LAYER=places
export PET_ZEELAND_BASELINE=/data/zeeland-tiles/zeeland-2m/pet.vrt
export PET_MAX_PLACE_TILES=24

docker compose up -d --build
python3 scripts/open_pet_pilot.py --baseline "$PET_ZEELAND_BASELINE"
```

Open the launcher’s link and choose **Start a fresh pilot**. An existing session can still point to the Middelburg map or an older Zeeland project. For the input paths and the command to generate a baseline if needed, see the [Zeeland setup and experiment notes](https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/feature/on-demand-multi-resolution/docs/middelburg-multi-resolution-experiment.md#enable-on-a-zeeland-machine).

### 3. Verify the feature in Zeeland

- **Search for Vlissingen.** Select it and check that the preview outlines the expected tiles. If there are no results, check that this is a fresh Zeeland session and that the configured file contains Vlissingen.
- **Click Calculate at 1 m.** Verify that the PET map updates and that an unselected area stays at 2 m.
- **Refine another place that shares a tile.** Verify that the shared tile is reused and the earlier refinement stays visible.
- **Check a coastal gap and test tree editing.** Verify that the 2 m result shows through where 1 m values are missing. Add and remove a tree whose effect crosses a 1 m / 2 m boundary, and confirm that another session still shows the original map.
- **Record the selected tile IDs and the first uncached request time.** This gives us evidence of what the feature selects and how long a request takes on the Zeeland setup.

## What we’ve verified so far

The two-tile Middelburg pilot verified native 2 m and 1 m generation, preservation of the 2 m baseline files, 2 m fallback through gaps in the 1 m results, and tree editing across a resolution boundary. Tests with controlled place polygons also verified tile selection, reuse between overlapping requests, and session isolation.

In a preliminary comparison on one Middelburg tile, the 2 m run took **1.353 s** and the 1 m run took **1.544 s**. That is about **12% less generation time** for the 2 m run. The final 2 m PET raster was about **74% smaller**. These figures come from one tile. Full Zeeland coverage, coastal behaviour and performance still need verification.

## Could this work for the whole Netherlands?

The same approach can use a nationwide place boundary file. That would supply the names and outlines needed for search. To preview and recalculate tiles across the Netherlands, we would also need a national 2 m PET baseline, the model inputs for that coverage, and to adapt and test any parts of the generator and configuration that assume Zeeland.

Once the place file is prepared, we can include it with the deployment data and configure it in advance. Users can then search by name without preparing a file or relying on an external lookup while using the app.