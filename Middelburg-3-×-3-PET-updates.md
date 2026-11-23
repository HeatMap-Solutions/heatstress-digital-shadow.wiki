When a user saves changes to heat stress measures, the `middelburg-3x3` implementation recalculates the affected areas of the Physiological Equivalent Temperature (PET) map. The app still displays the full PET map, with previous values preserved outside the recalculated areas.

## How the grid works

The implementation reuses Middelburg’s existing grid in `data/server/wind-speed-calc.geojson`. Each grid cell is **140 m wide and 280 m tall** in Dutch RD coordinates (EPSG:28992). A complete **3 × 3 neighbourhood covers 420 m east to west and 840 m north to south**. Each grid cell contains many 1 m PET raster pixels.

1. **Find what changed.** The frontend sends the current objects with stable IDs and converts their coordinates to Dutch RD. QGIS compares the objects with the last successful save for the session. An addition marks the new location, a deletion marks the old location, and a move marks both.
2. **Select the cells.** QGIS finds the row and column containing each changed location. It selects that cell and its eight immediate neighbours, including diagonals. For example, an edit in column 12, row 7 selects columns 11–13 and rows 6–8. At the grid edge, fewer cells may be available. Overlapping selections are counted once, and distant edits can be processed separately without recalculating the gap between them.
3. **Recalculate PET.** QGIS crops the input rasters to each selected region and reads up to 16 m of extra data around its edges. This buffer gives operations such as hillshade and filling missing pixels context near the crop boundary. The calculation includes current objects whose footprints can affect the region, including objects that did not change.
4. **Publish the result.** QGIS copies the previous session raster, or the baseline raster on the first save, and writes back only the selected regions. It refreshes the display overviews and publishes the new raster reference and saved object list together. After the first successful save, saving again without changes skips recalculation.

The 3 × 3 neighbourhood defines **where to recalculate**. A tree’s physical footprint is determined separately.

## Verify the update locally

Run the app from a checkout that includes the 3 × 3 implementation. With the standard local Docker setup, open `http://localhost:5173`. Start a fresh session, zoom into the coloured Middelburg PET area, place one tree well inside the coverage, and click **Save**.

In browser DevTools, open **Network**, select `update-pet`, and inspect **Response**. The `updated_cells` field lists recalculated cells as `[column, row]` pairs. A single interior tree should select nine cells when the full neighbourhood has coverage. The response also includes `timings_seconds` for the calculation stages.

## Where the code lives

| File | Responsibility |
| --- | --- |
| `frontend/src/features/objects/useUserObjectsLayer.ts` and `useUserObjectsLayer.test.ts` | Send stable object IDs with Save requests and test the request payload. |
| `backend/src/api/models/point.py` and `qgis/src/api/models/point.py` | Accept optional object IDs and support older clients. |
| `qgis/src/api/controllers/pet_controller.py` | Route PET updates to the local recalculation service. |
| `qgis/src/services/scenario_grid.py` | Load and validate the grid, locate cells, select neighbours, and group selected cells into processing regions. |
| `qgis/src/services/local_pet_service.py` | Compare saves, crop inputs, recalculate PET, patch the raster, and publish the scenario. |
| `qgis/src/services/pet_service.py` and `qgis/src/services/raster_service.py` | Run calculations on aligned raster crops and support repeatable foliage sampling. |
| `qgis/src/utils/update_qgis_project.py` | Publish the updated raster reference and scenario state together. |
| `qgis/tests/test_local_pet.py` and `qgis/tools/validate_local_pet.py` | Test edits and failure cases, and provide a tool to compare local output with a full recalculation. |
