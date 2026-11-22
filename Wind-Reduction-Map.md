The Zeeland wind model estimates pedestrian-height wind for a fixed **west-wind scenario**. It uses terrain and surface elevation to estimate building and tree heights, measures the parts of those height surfaces facing the wind, and calculates one value per wind grid cell. The repository contains a standalone wind export and a separate workflow that feeds wind into the heat-stress map.

## Zeeland workflows

| Workflow | Wind cell width × height | Elevation and working rasters | Output |
| --- | --- | --- | --- |
| [Standalone wind export][batch] (`feature/windmap-expansion`) | 250 × 125 m | AHN5 DSM and DTM, average-resampled to 1 m | `output/zeeland-wind/zeeland-wind.gpkg` |
| [Regional heat-stress application][setup] (`feature/zeeland-2m-verified`) | 140 × 280 m | Retained AHN3 sources, prepared as 1 m elevation views and resampled to 2 m for the wind calculation | `wind-speed-calc.geojson`, `pet-zones.gpkg`, and QGIS wind layers |

Both use RD New (EPSG:28992). The wind raster pixel size determines how finely the model samples obstacle geometry. The wind cell size determines the area over which those samples are aggregated. The 2 m PET raster can therefore contain many pixels that share the same wind input.

## Core calculation for one extent

| File | Processing | Main output |
| --- | --- | --- |
| [`wind_service.py`][wind] | Runs the steps below in order. Supplies the wind direction, grid size, raster resolution and model parameters. | Run directory, `run-settings.json`, `wind-grid.gpkg` |
| [`height_service.py`][height] | Resamples the digital surface model (DSM) and digital terrain model (DTM). Interpolates gaps in the DTM, fills remaining DTM gaps with zero and computes `max(DSM − DTM, 0)`. | `height.tif`, estimated height above ground |
| [`wfs_service.py`][wfs] | Imports buildings and trees in the standard wind service. The province workflows inject local vector sources prepared from BAG building footprints and BGT tree points. | Building and tree GeoPackages |
| [`rasterization_service.py`][raster] | Rasterizes building footprints and tree-point buffers. The default tree buffer radius is 3 m. `height_service.py` multiplies the height raster by each matching mask. | Building and tree mask and height rasters |
| [`aspect_service.py`][aspect] | Runs GDAL Aspect on each masked height raster, classifies pixels into cardinal directions and keeps pixels in the selected direction within the object mask. West is 225° inclusive to 315° exclusive. | `buildings-aspect-west.tif` and `trees-aspect-west.tif` |
| [`grid_utils.py`][utils] | Creates the rectangular grid and calculates zonal statistics. Counts tree points and building centroids in each cell. | Per-cell height means, directional pixel counts and object counts |
| [`grid_service.py`][grid] | Estimates frontal area, calculates weighted frontal-area density, selects wind-profile coefficients and estimates wind at pedestrian height. | `lambda_total`, `u_h`, and `u_1_2` in `wind-grid.gpkg` |

### Frontal area and obstacle density

For buildings and trees separately, the model uses the mean height, the number of valid pixels facing the wind, and the number of objects in the cell. It raises valid mean heights below 5 m for buildings or 3 m for trees to those thresholds. Missing means stay `NULL`. The thresholds apply to cell means.

```text
frontal_side = sqrt(directional_pixel_count × object_count × pixel_area)
frontal_area = frontal_side × mean_height
lambda_type  = frontal_area / (grid_width × grid_height)
lambda_total = 0.6 × lambda_buildings + 0.3 × lambda_trees + 0.015
```

The standalone calculation implicitly uses a pixel area of 1 m². The verified branch [reads pixel area from the directional raster][pixel-area], so each 2 × 2 m pixel contributes 4 m² in the equation. The two grid cell areas are 31,250 m² and 39,200 m², respectively.

### Wind profile

[`grid_service.py`][grid] selects the coefficients below from `lambda_total`.

| `lambda_total` | `d_h` | `zw_h` | `z0_h` | `a_h` | `b_coeff` |
| --- | ---: | ---: | ---: | ---: | ---: |
| Less than 0.08 | 0.066 | 2.0 | 0.048 | −0.35 | 0.56 |
| 0.08 to below 0.135 | 0.26 | 2.5 | 0.071 | −0.35 | 0.50 |
| 0.135 to below 0.18 | 0.32 | 2.7 | 0.084 | −0.34 | 0.48 |
| 0.18 to below 0.265 | 0.47 | 1.5 | 0.080 | −0.56 | 0.66 |
| 0.265 or higher | 0.57 | 1.2 | 0.077 | −0.85 | 0.92 |

Using the defaults, `H` is the adjusted building-height mean, `b` is `b_coeff`, and `ln` is the natural logarithm.

```text
u_zw  = 1.3084 × ln((zw_h − d_h) / z0_h) / ln((60 − d_h) / z0_h)
u_*   = 0.4 × 1.3084 / ln((60 − d_h) / z0_h)
u_h   = −(u_* / b) × ln((a_h + b × zw_h) / (a_h + b × H)) + u_zw
u_1_2 = u_h × exp(9.8 × lambda_total × (1.2 / H − 1))
```

The reference speed is fixed at 1.3084 at 60 m, and the default target height is 1.2 m. Trees contribute to `lambda_total`, while the last two equations use mean building height. The core service stores zero if the final expression evaluates to `NULL`. The provincial workflows use intermediate fields to identify missing calculations.

## Standalone AHN5 wind export

1. [`scripts/run_zeeland_wind.py`][batch] reads the Zeeland land-tile inventory and refreshes DSM/DTM URLs from the official AHN index. A full 5,000 × 6,250 m AHN tile has 20 columns and 50 rows of wind cells. The batch can reuse completed tiles, and it records the status of each tile in `batch-state.json`.
2. [`scripts/run_neighbour_wind.py`][tile] downloads the AHN5 data, checks the bounds and average-resamples elevations to 1 m. It retrieves all pages of PDOK BAG and BGT features for the requested extent, deduplicates by identifier, filters statuses and transforms the features to EPSG:28992. It passes the local elevation and vector inputs to `WindService`. The feature request includes a small buffer, while the elevation calculation stays within the tile extent.
3. The [assembly step][assembly] checks dimensions and alignment, then clips completed polygons to the province boundary and candidate land mask. Wind is calculated before clipping, so coastal fragments retain the full cell's value. The output layer `wind_zeeland_land_candidate` preserves `u_1_2`. For a legacy zero with missing `lambda_total` or `u_h`, it sets `quality = missing_calculation` and leaves `display_u` empty. The `tile_coverage` layer records the whole inventory.
4. [`scripts/finalize_zeeland_wind.py`][finalize] runs the [structural verifier][verify] and [QGIS preview generator][preview]. Verification checks the CRS, geometries, unique grid IDs, area and value handling. The preview styles `display_u` and shows missing calculations and unfinished tile coverage separately. A finished batch may include explicit gaps.

## Wind in the Zeeland heat-stress application

1. [`qgis/tools/prepare_walcheren.py`][prepare] prepares the regional inputs. The 2 m configuration uses 1 m averaged elevation views and a 2 m grid for PET inputs such as sky-view factor and land use. Categorical land use uses nearest-neighbour resampling. The regional wind generator passes a 2 m working resolution to `WindService`. The verified [height service][verified-height] uses `10 / raster_resolution` as the interpolation distance in pixels, keeping the DTM search distance at 10 m.
2. [`qgis/tools/generate_walcheren.py`][generate] divides the region into working windows of up to 2,800 × 2,800 m, or 20 × 10 wind cells. It skips windows without supported land. For the other windows it crops the elevation, selects cached BAG/BGT vectors, adds one wind cell of context where available, and keeps only core results when assembling the grid. It writes `app-data/server/wind-speed-calc.geojson`. A cell has usable raw wind when `lambda_total`, `u_h` and `u_1_2` are finite.
3. [`qgis/src/services/geojson_service.py`][scale] converts raw wind to the scaled pedestrian wind used in PET. PET stands for Physiological Equivalent Temperature. The default 10 m reference speed used for scaling is `ff10 = 7.677`.

   ```text
   geschaalde_u_1_2 = ff10 × ((u_1_2 − 0.0796) × 0.9175 + 0.1254)
   ```

   If the scaled result is below 0.5, the code replaces it with `ff10 − scaled result`. For unavailable raw wind, the [regional generator][zones] then assigns a provisional **7.5 m/s** to `geschaalde_u_1_2` and publishes raw `u_1_2` as `NULL` in `pet-zones.gpkg`. [`pet_service.py`][pet] uses the scaled field for both sun and shade calculations.

| Published layer | Field | Interpretation |
| --- | --- | --- |
| `wind-speed-calc` | `u_1_2` | Raw model result. Unavailable values are blank in the published zones. |
| `wind` | `geschaalde_u_1_2` | Wind used in PET. Contains scaled model wind and the 7.5 m/s fallback. |

The recorded 2 m trial used fallback wind for approximately **90.45% of supported PET pixels**. The result documents coverage and software behaviour. Physical accuracy and a quantitative assessment of seams between windows remain open. [Trial setup and results][setup]

## Comparing results with Middelburg

For a cell-by-cell comparison on the 140 × 280 m grid, match the grid origin, direction, elevation sources and working raster resolution, then compare the same attribute. `u_1_2` is the raw wind, `display_u` is the standalone export's display field with missing values blanked, and `geschaalde_u_1_2` is the scaled PET input. If the values agree but the maps appear visually inverted, check the direction and class breaks of the colour ramps.

[batch]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/scripts/run_zeeland_wind.py
[tile]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/scripts/run_neighbour_wind.py
[assembly]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/scripts/run_zeeland_wind.py#L145
[finalize]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/scripts/finalize_zeeland_wind.py
[verify]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/scripts/verify_zeeland_wind.py
[preview]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/scripts/preview_zeeland_wind.py
[wind]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/services/wind/wind_service.py
[height]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/services/wind/height_service.py
[wfs]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/services/wind/wfs_service.py
[raster]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/services/wind/rasterization_service.py
[aspect]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/services/wind/aspect_service.py
[utils]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/utils/grid_utils.py
[grid]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/4fe2ae3b052fc218b63441c13a9a50f1da1f9a31/qgis/src/services/wind/grid_service.py
[setup]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/ZEELAND_2M_SETUP.md
[pixel-area]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/src/services/wind/grid_service.py#L39
[verified-height]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/src/services/wind/height_service.py#L43
[prepare]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/tools/prepare_walcheren.py
[generate]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/tools/generate_walcheren.py#L195
[zones]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/tools/generate_walcheren.py#L353
[scale]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/src/services/geojson_service.py#L9
[pet]: https://github.com/HeatMap-Solutions/heatstress-digital-shadow/blob/d4531551b5b74013384415dd46121d089261e0ca/qgis/src/services/pet_service.py
