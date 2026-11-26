# Testing and validation of the Zeeland PET map
 
This page describes every check we have for the PET map: what each one tests, how to run it, how to read the result, and what we found. It covers the `qgis` service on the branch with the Zeeland pipeline.
 
There are two different questions, and we use different tools for each:
 
| Question | Tool | Kind |
|---|---|---|
| **Does the code do what the model says, and does it keep doing that?** | Automated tests (`qgis/tests/`) | pytest, pass or fail |
| **How does our map compare with other maps?** | Validation tools (`qgis/tools/compare_*.py`) | Measurements, no pass or fail |
 
The tests prove that our implementation is correct and stays correct. The validation tools measure how close the result is to the original Middelburg map and to the province's heat maps. A test can pass while the map still differs from the province's map: that difference comes from the model, not from the code (see [Validation results](#validation-results)).
 
---
 
## Contents
 
1. [Quick start](#quick-start)
2. [Overview of all tests](#overview-of-all-tests)
3. [Formula tests: `test_pet_formulas.py`](#1-formula-tests-test_pet_formulaspy)
4. [Tree update tests: `test_local_pet.py`](#2-tree-update-tests-test_local_petpy)
5. [Regression test: `test_pet_map_regression.py`](#3-regression-test-test_pet_map_regressionpy)
6. [Comparison tool tests: `test_reference_comparison.py`](#4-comparison-tool-tests-test_reference_comparisonpy)
7. [Validation tool: `compare_pet.py`](#validation-tool-1-compare_petpy)
8. [Validation tool: `compare_hittestresskaart.py`](#validation-tool-2-compare_hittestresskaartpy)
9. [Test run results](#test-run-results)
10. [Validation results](#validation-results)
11. [What is not tested](#what-is-not-tested)
12. [When to run what](#when-to-run-what)
13. [When a test fails](#when-a-test-fails)
14. [Troubleshooting](#troubleshooting)
---
 
## Quick start
 
Everything runs inside the `qgis` Docker container, which has QGIS, GDAL and pytest installed.
 
```powershell
docker compose up -d
 
docker exec -w /app qgis python3 -m pytest tests/test_pet_formulas.py -v
docker exec -w /app qgis python3 -m pytest tests/test_local_pet.py -v
docker exec -w /app qgis python3 -m pytest tests/test_pet_map_regression.py -v
docker exec -w /app qgis python3 -m pytest tests/test_reference_comparison.py -v
```
 
Run the files **one at a time**, not the whole `tests/` folder. `tests/test_wind_pipeline.py` belongs to the wind part, calls PDOK live and needs Middelburg wind data, so it is slow and can fail for reasons unrelated to the PET map.
 
Expected result:
 
| File | Tests | Time | Needs |
|---|---|---|---|
| `test_pet_formulas.py` | 19 passed | < 1 s | nothing |
| `test_local_pet.py` | 22 passed | ~15 s | nothing |
| `test_pet_map_regression.py` | 4 passed | ~25 s | the real data in `/data` and a reference run |
| `test_reference_comparison.py` | 6 passed | < 1 s | nothing |
| **Total** | **51 passed** | | |
 
`test_local_pet.py` shows about 27 warnings about `QgsVectorFileWriter.writeAsVectorFormat()` being deprecated. They come from `raster_service.py` (the tree burning code) and do not affect the results.
 
---
 
## Overview of all tests
 
| Level | File | What it answers | Data |
|---|---|---|---|
| Unit | `test_pet_formulas.py` | Does every formula calculate what the Standaard Stresstest Hitte says? | None, values worked out by hand |
| Integration | `test_local_pet.py` | Does the tree update work end to end, and is its result exact? | A small synthetic data set made in a temporary folder |
| Regression | `test_pet_map_regression.py` | Does the map still give exactly what it gave before? | One real tile + a reference run |
| Unit | `test_reference_comparison.py` | Does the comparison tool sample, query and summarise correctly? | A synthetic map + a fake server |
 
`tests/conftest.py` starts QGIS once for the whole test session (fixture `qgis_app`), because the tree update uses QGIS processing.
 
---
 
## 1. Formula tests: `test_pet_formulas.py`
 
**What it tests:** every function in `qgis/src/services/pet_formulas.py`, the single place where the PET model lives. Both the map (`pet_map_service.py`) and the tree update (`local_pet_service.py`) import this module, so these tests cover the formulas of both.
 
**How:** each formula gets simple inputs whose answer can be **worked out by hand** from the formula text, or comes from a **published source**. The expected values do not come from our own code, so a test cannot pass just because the code agrees with itself. A few tests check **direction** instead of a number (more vegetation → cooler air).
 
| Test | Checks |
|---|---|
| `test_wind_speed_from_the_wind_factor` | Wind factor → wind speed: 7.677 × ((u − 0.0796) × 0.9175 + 0.1254) |
| `test_wind_speed_below_half_a_metre_is_mirrored_as_in_main` | The original rule: a speed below 0.5 m/s becomes 7.677 − speed |
| `test_air_temperature_is_the_base_temperature_without_urban_heat_island` | SVF 1 and vegetation 1 → no heat island → exactly 28.3 °C |
| `test_air_temperature_known_value` | SVF 0.5, vegetation 0.5 → 31.059 °C (base 4.962 × UHI factor 0.556 for 1 July 18:00) |
| `test_more_vegetation_and_open_sky_give_cooler_air` | More green or more open sky → lower air temperature |
| `test_wet_bulb_matches_stull_2011` | Wet bulb against the example in Stull (2011): 20 °C and 50 % → 13.7 °C |
| `test_partial_pet_shadow_known_value` | Wind 1 m/s (ln u = 0): −12.14 + 1.25 × 30 + 0.060 × 20 = 26.56 |
| `test_partial_pet_sun_known_value_with_phi_in_radians` | Partial sun PET with PHI read as radians, as in the original (see below) |
| `test_more_wind_lowers_the_pet_in_the_shade` | More wind → lower PET in the shade |
| `test_wind_effect_in_the_sun_follows_phi_in_radians` | With PHI in radians, more wind gives a slightly higher sun PET (+0.156 per unit of ln u) |
| `test_total_pet_sun_known_value` | 30 + 0.546 × 3 + 1.94 × 1 = 33.578 |
| `test_paved_surface_is_hotter_in_the_sun_than_vegetation` | Paved (Bowen 3) is 0.546 × 2.6 °C warmer than green (Bowen 0.4) |
| `test_total_pet_shadow_known_values` | Open sky: 26.563; closed sky: 29.434 (long-wave term with Stefan–Boltzmann) |
| `test_combine_uses_the_hillshade_threshold_and_keeps_no_data` | Hillshade > 127 → sun PET; ≤ 127 → shade PET; no hillshade → NoData |
| `test_no_data_stays_no_data` | A missing input gives a missing result, never a made-up number |
| `test_sun_position_is_a_summer_afternoon` | The fixed shadow moment gives a south-west sun at 40–60° height |
| `test_flat_ground_is_in_the_sun` | A flat surface is fully in the sun, on the 1 m grid |
| `test_hillshade_edges_have_no_data` | The outer pixels of a hillshade have no value (`computeEdges=False`, as in the original) |
| `test_steep_slope_facing_away_from_the_sun_is_in_the_shade` | Ground dropping steeply towards the north-east is in the shade |
 
### The PHI tests (deliberately pinned behaviour)
 
In the original Middelburg model, `PHI = 44` (the sun height in degrees) is passed to `math.sin()`, which reads it as **44 radians**: sin = 0.018 instead of 0.695. We kept this so the Zeeland map matches the original, and two tests **pin** it:
 
- `test_partial_pet_sun_known_value_with_phi_in_radians`
- `test_wind_effect_in_the_sun_follows_phi_in_radians`
If someone changes PHI, these tests fail with a comment that explains why. That is intended: changing PHI changes every sun pixel, so it must be a decision taken with the client, not an accident. When the decision is made, update these two tests together with the code.
 
---
 
## 2. Tree update tests: `test_local_pet.py`
 
**What it tests:** the 3 × 3 tree update in `qgis/src/services/local_pet_service.py`, plus the wind grid logic in `scenario_grid.py`. This is the code behind `/pet/update`: a user places a tree, only the 3 × 3 wind cells around it are recalculated, and the result is shown as *PET (Updated)*.
 
### How it works without real data
 
The module fixture `prepared` builds a small fake world in a temporary folder:
 
- A wind grid of **7 × 7 cells** of 40 × 80 m (`write_grid`).
- A sloping surface model at 0.5 m with one raised block, a "building".
- Constant values for Bowen ratio (0.7), SVF (0.6), partial sun PET (30) and shade PET (24), each with a **strip of NoData** across a cell boundary.
- A **shared map** ("baseline") calculated from those inputs without trees.
`make_service()` points the service at these files instead of the paths in `area.py`, and `make_session()` creates a session folder with a `map.qgz`, as the backend does. No internet, no Zeeland data and no running app are needed.
 
### The main check: `assert_matches_full`
 
After an update, this helper recalculates the **whole** fake area with the same trees, and requires:
 
1. **Inside** the updated cells, every pixel is **exactly equal** to the full recalculation (`np.testing.assert_array_equal`, no tolerance).
2. **Outside** the updated cells, every pixel is exactly what it was before the update.
3. The session map has the same size and grid as the shared map.
4. Where the shared map is NoData (water), the result stays NoData.
If all four hold, recalculating only the 3 × 3 cells is provably the same as recalculating everything.
 
### The tests
 
| Test | Checks |
|---|---|
| `test_grid_indices_edges_and_exact_union` | Cell lookup, neighbours at the grid edges, merging cells into rectangles |
| `test_grid_rejects_inconsistent_geometry` | A grid file with wrong cell geometry is refused |
| `test_point_ids_and_invalid_values` | Tree validation: ids, negative or missing values |
| `test_single_tree_exact_against_full_and_noop` | One tree updates 9 cells and is exact; sending the same trees again changes nothing |
| `test_boundaries_distant_and_overlapping_trees` (×5) | A tree exactly on a cell corner, trees in opposite corners, two overlapping trees |
| `test_move_property_change_and_delete` | Moving a tree updates its old and new cells (18); deleting all trees gives back the shared map exactly |
| `test_shared_map_is_never_written` | The shared map's bytes and modification time never change |
| `test_session_map_is_the_shared_map_plus_small_patches` | The output is a VRT; one patch of exactly 3 × 3 cells, with 4 overview levels |
| `test_update_keeps_the_shared_maps_no_data` | A tree next to water does not spread PET values into the water |
| `test_failure_keeps_published_state_and_previous_raster` | A calculation that fails halfway leaves the session exactly as it was |
| `test_invalid_requests_do_not_publish` | A tree outside the map, a radius too large or negative, an invalid session id: refused, nothing changed |
| `test_empty_first_save_and_restart` | Saving with no trees works, and survives a restart of the service |
| `test_input_signature_change_requires_new_session` | Changed inputs → the session refuses further updates |
| `test_republishing_the_map_requires_new_session` | After `publish_pet_map.py` (same content, new file time), old sessions are refused |
| `test_publication_failure_does_not_commit_objects` | If writing the project fails, no trees or patches are kept |
| `test_same_session_updates_are_serialized` | Two updates of one session never run at the same time (the file lock) |
| `test_separate_sessions_retain_independent_state` | Two sessions do not see each other's trees |
| `test_reordered_overlapping_objects_are_recalculated` | Changing the order of overlapping trees is recalculated correctly |
 
### What these tests found during development
 
- **Water bleed:** before the fix, gap filling spread PET values into canals next to a tree. `test_update_keeps_the_shared_maps_no_data` covers the fix (patches are masked with the shared map's NoData).
- **Sessions after publishing:** `test_republishing_the_map_requires_new_session` documents the 400 error you get in the app after running `publish_pet_map.py`. It is intended behaviour: the fix is a new session.
---
 
## 3. Regression test: `test_pet_map_regression.py`
 
**What it tests:** that the map calculation (`pet_map_service.py`) still gives **exactly** the same result as before. Any change to the formulas, the inputs, the tiling or the masking shows up here.
 
**How:**
 
1. `generate()` calculates one real tile, `t_010_013` (x 30,000–32,800, y 388,150–390,950 in RD New, near Middelburg), into a temporary folder.
2. The test compares four layers of that tile with the same tile in the **reference run**:
   - `tiles` (the PET),
   - `tiles-svf`, `tiles-sun-partial`, `tiles-shadow-pet` (the layers the tree update reads).
3. Each must have the same grid, the same NoData value, and **every pixel exactly equal**.
**Reference run:** by default `/data/zeeland-tiles/zeeland-1m-3x3`. Use another run with:
 
```powershell
docker exec -w /app -e PET_REFERENCE_RUN=/data/zeeland-tiles/zeeland-1m qgis python3 -m pytest tests/test_pet_map_regression.py -v
```
 
`zeeland-1m` (the run currently published) and `zeeland-1m-3x3` are identical (0 different pixels), so either works. If the reference run is missing, the test is **skipped**, not failed.
 
This test automates the check we did by hand after every refactor step (a pilot run plus `compare_pet.py`, expecting 0 differences).
 
---
 
## 4. Comparison tool tests: `test_reference_comparison.py`
 
**What it tests:** `qgis/src/services/reference_comparison.py`, the logic behind `compare_hittestresskaart.py`. It uses a small synthetic map and a **fake server**, so no internet is needed.
 
| Test | Checks |
|---|---|
| `test_points_only_where_our_map_has_a_value` | Random points are only drawn where our map has a value; sun/shade is detected correctly |
| `test_same_seed_gives_the_same_points` | The same seed gives the same points; another seed gives other points |
| `test_points_are_pixel_centres_with_wgs84` | Points are pixel centres, and the WGS84 coordinates are longitude first |
| `test_summary_known_values` | Mean difference, mean absolute difference, RMSE and "within X °C" on known numbers |
| `test_summary_without_pairs` | No overlapping values → an empty summary instead of an error |
| `test_compare_splits_sun_and_shade` | Results are split into sun and shade; points where the reference has no value are counted |
 
---
 
## Validation tool 1: `compare_pet.py`
 
**What it does:** compares two PET maps **pixel by pixel** on the area they share. Both must have the same pixel size and lie on the same pixel grid, which is true for all our runs and for the original Middelburg map.
 
```powershell
docker exec qgis python3 /app/tools/compare_pet.py A.vrt B.tif
docker exec qgis python3 /app/tools/compare_pet.py A.vrt B.tif --diff /data/validation/a-minus-b.tif
```
 
Differences are always **A − B**, so a positive number means A is warmer. The exit code is 0 only when the maps are identical, so it can be used as a regression check.
 
| Output | Meaning |
|---|---|
| `compared_pixels` | Pixels in the shared area |
| `both_valid` | Pixels where both maps have a value |
| `valid_in_a_only`, `valid_in_b_only` | Pixels with a value in only one map (water, edges) |
| `different_values` | Pixels that are not exactly equal |
| `max_abs_difference` | Largest difference (°C) |
| `mean_a`, `mean_b` | Average PET of each map |
| `mean_difference` | Average of A − B |
| `mean_abs_difference`, `rmse` | Average size of the difference; RMSE weighs outliers more |
| `correlation` | 1 = the same pattern of warm and cool spots |
| `within_0.1C_pct` … `within_2.0C_pct` | Share of pixels within 0.1 / 0.5 / 1 / 2 °C |
| `difference_map` | With `--diff`: a GeoTIFF of A − B to open in QGIS |
 
**Viewing the difference map in QGIS:** Properties → Symbology → *Singleband pseudocolor*, colour ramp *RdBu* (inverted, so red = A warmer), min −0.5, max 0.5. To click all values at once, build a three-band VRT (band 1 = A, band 2 = B, band 3 = difference):
 
```powershell
docker exec -w /data/validation qgis gdalbuildvrt -overwrite -separate compare-middelburg.vrt ../zeeland-tiles/zeeland-1m/pet.vrt ../_archive/middelburg/server/pet-version-1.tif zeeland-minus-middelburg.tif
```
 
Run it from the `validation` folder with relative paths, otherwise QGIS on Windows cannot find the files.
 
---
 
## Validation tool 2: `compare_hittestresskaart.py`
 
**What it does:** compares our map with the province's published PET maps at **random points**. The province publishes its maps on a GeoServer (`opengeodata.zeeland.nl`) in RD New, the same coordinate system as ours, so the same x, y is the same spot on both maps. No manual coordinate copying is involved.
 
```powershell
docker exec qgis python3 /app/tools/compare_hittestresskaart.py                       # 200 points, seed 42
docker exec qgis python3 /app/tools/compare_hittestresskaart.py --points 500 --seed 7
docker exec qgis python3 /app/tools/compare_hittestresskaart.py --pet /data/zeeland-tiles/<run>/pet.vrt
docker exec qgis python3 /app/tools/compare_hittestresskaart.py --layer kli:Hittekaart_gevoelstemp_Huidig_2023
```
 
**How it works:**
 
1. Draws random pixels from **our** map, only where it has a value. A fixed **seed** gives the same points every run, so runs can be compared over time.
2. For each point it records our PET, whether our pixel uses the **sun or shade** formula, and the SVF.
3. Asks the province's server for its value at that RD point (WMS `GetFeatureInfo`). Values outside −30 to 80 °C are treated as "no value".
4. Summarises the differences for **all points, sun points and shade points** separately. PHI only affects sun pixels, so a sun/shade split helps find the cause of a difference.
**Reference layers** (set in `area.py` as `REFERENCE_LAYERS`):
 
| Layer | Description |
|---|---|
| `klimaat:Hittestress_1_juli_2015` | PET heat map Zeeland by TAUW (2023), weather of **1 July 2015**, the same day as our model. The fairest reference. |
| `rasters:geokma_httstrkrtrst` | PET hittekaart Provincie Zeeland, the "Hittestresskaart" in the dataportaal |
 
Other layers on the same server can be added with `--layer`, for example `kli:Hittekaart_gevoelstemp_Huidig_2023` or `klimaat:Hittestress_25_juli_2019`.
 
**Output** in `/data/validation/<run>-seed<seed>-n<points>/`:
 
- `points.csv`: one row per point with RD x/y, lon/lat (to look the point up in the app), our PET, sun/shade, SVF, and per layer the reference value and the difference.
- `summary.json`: per layer and per part (all, sun, shade): `compared`, `ours_mean`, `reference_mean`, `mean_difference` (ours − reference), `mean_abs_difference`, `rmse`, `correlation`, `within_1C_pct` / `2C` / `3C`, and `reference_no_value`.
It sends two requests per point, so 200 points take a few minutes and need internet. Do not run it live in a demo; show the saved results instead.
 
---
 
## Test run results
 
Recorded on 24–25 November 2026 in the `qgis` container (Python 3.13.7, pytest 9.1.1), on the refactored branch with the published run `zeeland-1m`.
 
| File | Result | Time |
|---|---|---|
| `test_pet_formulas.py` | **19 passed** | 0.88 s |
| `test_local_pet.py` | **22 passed**, 27 warnings (deprecation in `raster_service.py`, harmless) | 15.14 s |
| `test_pet_map_regression.py` | **4 passed** (reference `zeeland-1m-3x3`) | 24.02 s |
| `test_reference_comparison.py` | 6 passed outside the container during development; record the container run here | < 1 s |
 
Before the refactor, `test_local_pet.py` had **16 errors**: it expected the Middelburg file names and a full copy of the map per session. It was rewritten for the tiles run and the session patches.
 
<details>
<summary>Full output: <code>test_pet_formulas.py</code></summary>
```
collected 19 items
tests/test_pet_formulas.py::test_wind_speed_from_the_wind_factor PASSED
tests/test_pet_formulas.py::test_wind_speed_below_half_a_metre_is_mirrored_as_in_main PASSED
tests/test_pet_formulas.py::test_air_temperature_is_the_base_temperature_without_urban_heat_island PASSED
tests/test_pet_formulas.py::test_air_temperature_known_value PASSED
tests/test_pet_formulas.py::test_more_vegetation_and_open_sky_give_cooler_air PASSED
tests/test_pet_formulas.py::test_wet_bulb_matches_stull_2011 PASSED
tests/test_pet_formulas.py::test_partial_pet_shadow_known_value PASSED
tests/test_pet_formulas.py::test_partial_pet_sun_known_value_with_phi_in_radians PASSED
tests/test_pet_formulas.py::test_more_wind_lowers_the_pet_in_the_shade PASSED
tests/test_pet_formulas.py::test_wind_effect_in_the_sun_follows_phi_in_radians PASSED
tests/test_pet_formulas.py::test_total_pet_sun_known_value PASSED
tests/test_pet_formulas.py::test_paved_surface_is_hotter_in_the_sun_than_vegetation PASSED
tests/test_pet_formulas.py::test_total_pet_shadow_known_values PASSED
tests/test_pet_formulas.py::test_combine_uses_the_hillshade_threshold_and_keeps_no_data PASSED
tests/test_pet_formulas.py::test_no_data_stays_no_data PASSED
tests/test_pet_formulas.py::test_sun_position_is_a_summer_afternoon PASSED
tests/test_pet_formulas.py::test_flat_ground_is_in_the_sun PASSED
tests/test_pet_formulas.py::test_hillshade_edges_have_no_data PASSED
tests/test_pet_formulas.py::test_steep_slope_facing_away_from_the_sun_is_in_the_shade PASSED
============================== 19 passed in 0.88s ==============================
```
</details>
<details>
<summary>Full output: <code>test_local_pet.py</code></summary>
```
collected 22 items
tests/test_local_pet.py::test_grid_indices_edges_and_exact_union PASSED
tests/test_local_pet.py::test_grid_rejects_inconsistent_geometry PASSED
tests/test_local_pet.py::test_point_ids_and_invalid_values PASSED
tests/test_local_pet.py::test_single_tree_exact_against_full_and_noop PASSED
tests/test_local_pet.py::test_boundaries_distant_and_overlapping_trees[objects0] PASSED
tests/test_local_pet.py::test_boundaries_distant_and_overlapping_trees[objects1] PASSED
tests/test_local_pet.py::test_boundaries_distant_and_overlapping_trees[objects2] PASSED
tests/test_local_pet.py::test_boundaries_distant_and_overlapping_trees[objects3] PASSED
tests/test_local_pet.py::test_boundaries_distant_and_overlapping_trees[objects4] PASSED
tests/test_local_pet.py::test_move_property_change_and_delete PASSED
tests/test_local_pet.py::test_shared_map_is_never_written PASSED
tests/test_local_pet.py::test_session_map_is_the_shared_map_plus_small_patches PASSED
tests/test_local_pet.py::test_update_keeps_the_shared_maps_no_data PASSED
tests/test_local_pet.py::test_failure_keeps_published_state_and_previous_raster PASSED
tests/test_local_pet.py::test_invalid_requests_do_not_publish PASSED
tests/test_local_pet.py::test_empty_first_save_and_restart PASSED
tests/test_local_pet.py::test_input_signature_change_requires_new_session PASSED
tests/test_local_pet.py::test_republishing_the_map_requires_new_session PASSED
tests/test_local_pet.py::test_publication_failure_does_not_commit_objects PASSED
tests/test_local_pet.py::test_same_session_updates_are_serialized PASSED
tests/test_local_pet.py::test_separate_sessions_retain_independent_state PASSED
tests/test_local_pet.py::test_reordered_overlapping_objects_are_recalculated PASSED
 
=============================== warnings summary ===============================
tests/test_local_pet.py: 27 warnings
  /app/src/services/raster_service.py:507: DeprecationWarning: QgsVectorFileWriter.writeAsVectorFormat() is deprecated: Since 3.40. Use writeAsVectorFormatV2() instead.
======================= 22 passed, 27 warnings in 15.14s =======================
```
</details>
<details>
<summary>Full output: <code>test_pet_map_regression.py</code></summary>
```
collected 4 items
tests/test_pet_map_regression.py::test_tile_is_identical_to_the_reference_run[tiles] PASSED
tests/test_pet_map_regression.py::test_tile_is_identical_to_the_reference_run[tiles-svf] PASSED
tests/test_pet_map_regression.py::test_tile_is_identical_to_the_reference_run[tiles-sun-partial] PASSED
tests/test_pet_map_regression.py::test_tile_is_identical_to_the_reference_run[tiles-shadow-pet] PASSED
============================== 4 passed in 24.02s ==============================
```
</details>
### Manual checks during the refactor
 
Each refactor step was checked before it was committed:
 
| Check | Result |
|---|---|
| Pilot run (Middelburg area, 4 tiles) against `zeeland-1m-3x3` after steps 2, 3 and 4 | `different_values: 0`, `max_abs_difference: 0.0` every time |
| Wind grid rebuilt with `build_wind_grid.py` against the existing grid | Byte-identical (`cmp` printed nothing) |
| Full new run `zeeland-1m` (432 tiles, 2 h 10 min, 5.10 GB) against `zeeland-1m-3x3` | 0 differences |
| Tree update in the app: a tree next to a building and one next to water | Cooler area around the trees, no values spreading into the water, rest of the map unchanged |
| Bowen ratio and vegetation files made in QGIS against the Middelburg originals | 31,250,000 pixels, 0 differences |
 
---
 
## Validation results
 
### Our map against the original Middelburg map (all pixels)
 
`compare_pet.py zeeland-1m/pet.vrt _archive/middelburg/server/pet-version-1.tif`
 
| Measure | Value |
|---|---|
| Pixels with a value in both | 28,695,644 |
| Mean difference (ours − original) | **+0.0004 °C** |
| Mean absolute difference | 0.07 °C |
| RMSE | 0.16 °C |
| Correlation | **0.9988** |
| Within 0.1 / 0.5 / 1 / 2 °C | 81.7 % / 97.5 % / 99.75 % / 100 % |
| Value only in the original | 1,740,614 pixels (5.7 %) |
| Value only in ours | 22,619 pixels |
 
 
<details>
<summary>Full output: <code>compare_pet.py</code> against the original Middelburg map</summary>
```json
{
  "compared_pixels": 31261251,
  "both_valid": 28695644,
  "valid_in_one_only": 1763233,
  "valid_in_a_only": 22619,
  "valid_in_b_only": 1740614,
  "different_values": 28694279,
  "max_abs_difference": 10.170284271240234,
  "mean_a": 33.729,
  "mean_b": 33.728,
  "mean_difference": 0.0004,
  "mean_abs_difference": 0.0716,
  "rmse": 0.1566,
  "correlation": 0.9988,
  "within_0.1C_pct": 81.69,
  "within_0.5C_pct": 97.54,
  "within_1.0C_pct": 99.75,
  "within_2.0C_pct": 100.0
}
```
A = `zeeland-1m/pet.vrt` (ours), B = `_archive/middelburg/server/pet-version-1.tif` (original). Both maps have 33.53 °C as their most common value (about 1 million pixels each): the open-farmland plateau.
</details>
<img width="1000" height="1250" alt="image" src="https://github.com/user-attachments/assets/ba7e00bc-26aa-4270-bc3f-7fc7e458401c" />
![Zeeland map minus the original Middelburg map](images/middelburg_difference.png)
 
*Ours − original. Red = ours warmer, blue = ours cooler (full colour at ±0.5 °C), dark grey = only the original has a value, white = equal or both empty.*
 
**Conclusion:** our Zeeland implementation reproduces the original model. The remaining differences have known causes:
 
1. **Faint 140 × 280 m blocks:** the wind. Middelburg had its own wind per zone; Zeeland averages the wind team's 250 × 125 m cells.
2. **Stronger blocks along the bottom and right edge:** the original's zones at the edge of its map sheet were cut off; ours are complete thanks to the tile margin.
3. **Speckle in built-up areas (±0.2–0.5 °C):** SVF source and resampling, and the hillshade at building edges. A few pixels switch between sun and shade (maximum 10 °C).
4. **Ditches, ponds and canal banks:** values in the original, NoData in ours (water handling).
### Our map against the province's maps (200 random points, seed 42)
 
| Reference | Points | Mean difference | Mean abs. diff. | Within 1 °C | Within 2 °C | Correlation |
|---|---|---|---|---|---|---|
| TAUW 2023, 1 July 2015 | 187 | **−6.77 °C** | 6.82 °C | 0.5 % | 1.1 % | 0.47 |
| — sun points | 179 | −6.54 °C | 6.59 °C | 0.6 % | 1.1 % | 0.30 |
| — shade points | 8 | −11.97 °C | 11.97 °C | 0 % | 0 % | −0.63 |
| Hittestresskaart | 191 | **−2.73 °C** | 2.87 °C | 29.8 % | 52.9 % | 0.15 |
| — sun points | 183 | −2.40 °C | 2.54 °C | 31.1 % | 55.2 % | 0.12 |
| — shade points | 8 | −10.38 °C | 10.38 °C | 0 % | 0 % | −0.42 |
 
The reference had no value at 13 (TAUW) and 9 (Hittestresskaart) of the 200 points.
 
 
<details>
<summary>Full output: <code>summary.json</code> (seed 42, 200 points)</summary>
```json
{
  "pet": "/data/zeeland-tiles/zeeland-1m/pet.vrt",
  "points": 200,
  "seed": 42,
  "service": "https://opengeodata.zeeland.nl/geoserver/{workspace}/wms",
  "difference": "ours - reference (°C); > 0 means our map is warmer",
  "layers": {
    "klimaat:Hittestress_1_juli_2015": {
      "all":   {"compared": 187, "ours_mean": 33.57, "reference_mean": 40.34, "mean_difference": -6.77, "mean_abs_difference": 6.82, "rmse": 7.06, "correlation": 0.467, "within_1C_pct": 0.5, "within_2C_pct": 1.1, "within_3C_pct": 3.2},
      "sun":   {"compared": 179, "ours_mean": 33.98, "reference_mean": 40.51, "mean_difference": -6.54, "mean_abs_difference": 6.59, "rmse": 6.69, "correlation": 0.298, "within_1C_pct": 0.6, "within_2C_pct": 1.1, "within_3C_pct": 3.4},
      "shade": {"compared": 8, "ours_mean": 24.49, "reference_mean": 36.46, "mean_difference": -11.97, "mean_abs_difference": 11.97, "rmse": 12.82, "correlation": -0.63, "within_1C_pct": 0.0, "within_2C_pct": 0.0, "within_3C_pct": 0.0},
      "reference_no_value": 13
    },
    "rasters:geokma_httstrkrtrst": {
      "all":   {"compared": 191, "ours_mean": 33.58, "reference_mean": 36.31, "mean_difference": -2.73, "mean_abs_difference": 2.87, "rmse": 3.88, "correlation": 0.145, "within_1C_pct": 29.8, "within_2C_pct": 52.9, "within_3C_pct": 55.5},
      "sun":   {"compared": 183, "ours_mean": 33.98, "reference_mean": 36.38, "mean_difference": -2.4, "mean_abs_difference": 2.54, "rmse": 3.17, "correlation": 0.121, "within_1C_pct": 31.1, "within_2C_pct": 55.2, "within_3C_pct": 57.9},
      "shade": {"compared": 8, "ours_mean": 24.49, "reference_mean": 34.87, "mean_difference": -10.38, "mean_abs_difference": 10.38, "rmse": 11.42, "correlation": -0.42, "within_1C_pct": 0.0, "within_2C_pct": 0.0, "within_3C_pct": 0.0},
      "reference_no_value": 9
    }
  }
}
```
</details>
**Example points** from `points.csv` (one city point and typical farmland points):
 
| id | RD x | RD y | Ours (°C) | Sun/shade | SVF | TAUW (°C) | Hittestresskaart (°C) |
|---|---|---|---|---|---|---|---|
| 78 | 31,157.5 | 390,524.5 | 35.81 | sun | 0.811 | 47.04 | 41.03 |
| 60 | 31,552.5 | 387,318.5 | 36.56 | sun | 0.972 | 41.06 | 38.50 |
| 3 | 16,416.5 | 377,686.5 | 33.53 | sun | 0.999 | 40.29 | 34.61 |
| 15 | 57,854.5 | 372,242.5 | 33.53 | sun | 0.999 | 40.18 | 38.49 |
| 113 | 33,015.5 | 389,994.5 | 23.53 | shade | 0.961 | 36.15 | 38.51 |
| 171 | 67,332.5 | 375,183.5 | 22.28 | shade | 0.754 | 40.04 | 38.61 |
 
Point 78 is in Middelburg; points 3 and 15 show the farmland plateau (ours 33.53 everywhere, the Hittestresskaart switching between 34.61 and 38.49); points 113 and 171 are "shade" in our model (a slope facing away from the sun) but sunny in both reference maps.
 
Single-point check in Middelburg (RD 31,200, 391,500): ours 36.10 °C, TAUW 34.08 °C, Hittestresskaart 27.93 °C.
 
**How to read this:**
 
- **Most points are farmland.** 125 of the 200 points have an SVF of 0.99 or more. There our map gives about **33.5 °C** almost everywhere, TAUW about **40.2 °C**, and the Hittestresskaart one of two values (34.61 or 38.49 °C). Because the values are nearly constant on farmland, the correlation is low and says little.
- **The 33.5 °C plateau is in the original model too**, so the gap is a model difference, not a code error. The main suspect is **PHI read as radians**: it caps the sun PET on open land at about 33.5 °C whatever the wind. With PHI in degrees and little wind, the same formula gives about 40 °C. With our 7.5 m/s wind placeholder it would drop to about 28 °C, so PHI and the wind have to be decided together.
- **Shade:** our model calls a pixel shaded when the surface faces away from the sun (hillshade), not when a building casts a shadow. TAUW uses real shadow maps, which explains the large shade differences.
- **TAUW is the fairer reference:** it uses the same weather day as our model. The Hittestresskaart is a different, older product; its smaller average difference is a coincidence of levels, not agreement.
**Next steps for validation:**
 
1. Run the comparison on a Middelburg pilot with PHI in degrees and compare it with the current version (same seed, same points).
2. Ask the province for TAUW's *uitgangspuntennotitie* (method and settings).
3. Compare city areas separately; random points over Zeeland are mostly farmland.
---
 
## What is not tested
 
| Not covered | Why / where instead |
|---|---|
| Whether the map matches reality | That's validation (`compare_hittestresskaart.py`), not a pass/fail test |
| The full 432-tile run | Takes ~2 h; the regression test checks one tile, `compare_pet.py` checks full runs |
| The frontend (layers, tree placing, error messages) | Tested by hand in the app |
| How QGIS Server draws the map (styles, zoom levels) | Tested by hand in the app |
| The wind team's data and the wind pipeline | `test_wind_pipeline.py` (wind team) |
| Whether PHI, the wind placeholder and the shade definition are right | Model questions for the client; the PHI tests only pin the current behaviour |
| Windows/Docker environment issues (QGIS Server project cache, file permissions) | Fixed in `docker-compose.yml` and `update_qgis_project.py`; checked by hand |
 
---
 
## When to run what
 
| Situation | Run |
|---|---|
| Changed a formula or `pet_formulas.py` | `test_pet_formulas.py`, then `test_pet_map_regression.py` |
| Changed the tree update, `scenario_grid.py` or `raster_service.py` | `test_local_pet.py` |
| Changed `pet_map_service.py`, `area.py` or input data | `test_pet_map_regression.py`; for a new full run also `compare_pet.py` against the old run |
| Before merging into the main branch | All four test files |
| After a new full run | `compare_pet.py` against the previous run (expect 0 differences unless the change was intended) |
| To report to the client | `compare_pet.py` against the original Middelburg map, `compare_hittestresskaart.py` |
 
---
 
## When a test fails
 
1. **Was the change meant to change the result?**
   - **No:** it is a bug. For the map, `compare_pet.py --diff` shows where it differs; the formula tests show which formula. For the tree update, the failing assertion in `assert_matches_full` shows whether pixels inside or outside the updated cells changed.
   - **Yes** (for example a PHI fix agreed with the client): update the affected tests in the same commit, make a new full run, check it with `compare_pet.py`, and make it the new reference (`PET_REFERENCE_RUN` or the default in `test_pet_map_regression.py`).
2. Never loosen an exact comparison to a tolerance to make a test pass. Exact equality is what proves the tree update and the map are consistent.
---
 
## Troubleshooting
 
| Problem | Cause and fix |
|---|---|
| `ModuleNotFoundError: qgis` | Running outside the container. Use `docker exec -w /app qgis python3 -m pytest …` |
| Regression test **skipped** | The reference run is missing. Set `PET_REFERENCE_RUN` to an existing run |
| `test_wind_pipeline.py` fails or is slow | Not part of the PET tests; it calls PDOK and needs Middelburg wind data. Run the PET test files individually |
| Comparison tool hangs or errors | No internet in the container, or the province's server is down; the tool retries 3 times per request |
| `gdalbuildvrt` VRT not found in QGIS | It was built with absolute container paths (`/data/...`). Rebuild with `-w /data/validation` and relative paths |
| App update returns 400 after publishing | Intended: the session was made on the previous map. Clear `data/server/sessions` and the browser storage |
 