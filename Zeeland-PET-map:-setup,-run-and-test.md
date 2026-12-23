## Data downloads
 
| Part | Contents | Size | Link |
| --- | --- | --- | --- |
| 1 | `data\zeeland\` | 46.6 GB | [data\zeeland](https://filesender.surf.nl/?s=download&token=ca9e00d6-e7fd-4a5a-b957-49c219fbf25b) |
| 2 | `data\zeeland-tiles\` | 15.3 GB | [data\zeeland-tiles](https://filesender.surf.nl/?s=download&token=d34af296-03ab-42df-89f7-ab672baac3aa) |
| 3 | Everything else in `data\` | 1.3 GB | [data](https://filesender.surf.nl/?s=download&token=10330626-1e96-4730-8b63-0bde3295a486) |
 
## Requirements
 
All commands are for **PowerShell on Windows**, run from the repo root unless a step says otherwise.
 
| Needed | Minimum |
| --- | --- |
| Docker Desktop | Installed and running. Settings → Resources: at least **6 GB memory** for Docker (a run peaks at about 3.8 GB) |
| Git | Installed |
| Free disk space | **About 90 GB**: 64 GB for the data folder + about 17 GB per new Zeeland run |
| Internet | For the clone, the first build and the comparison with the official maps. **Not** needed during a run |
| Power | Laptop plugged in during a run (a full run takes about 2 hours) |
 
## 1. Get the code
 
```powershell
git clone https://github.com/HeatMap-Solutions/heatstress-digital-shadow.git
cd heatstress-digital-shadow
git checkout development
git pull
```
 
Set up the two environment files as in the [setup guide on the original wiki](https://github.com/jrcz-data-science-lab/heatstress-digital-shadow/wiki/1.-Setting-up-the-application) (steps 2 and 3):
 
- `backend\.env` (copy of `backend\.env.example`): `BAG_API_KEY`, `BASE_URL`, optionally `EP_ONLINE_API_KEY`
- `frontend\.env.local` (copy of `frontend\.env.example`): `VITE_CESIUM_ION_TOKEN`
 
## 2. Put the data folder back together
 
The data folder comes in **3 parts, 63.2 GB in total** (links at the top). Put all three into the repo's `data\` folder, so `zeeland\` and `zeeland-tiles\` end up directly under `data\`. Overwrite the files that are already there (`.gitignore`, `README.md`, `.gitkeep`).
 
| Part | Goes to | Size | Files (about) |
| --- | --- | --- | --- |
| 1 | `data\zeeland\` | 46.6 GB | 250 |
| 2 | `data\zeeland-tiles\` | 15.3 GB | 870 |
| 3 | everything else, directly in `data\` (`server\`, `validation\`, `json\`, `raster\`, …) | 1.3 GB | 40 |
 
The result must look like this:
 
```
data\
├── zeeland\
│   ├── acquisition-20261005\
│   │   ├── ahn3-dsm\          R_65DN1.zip
│   │   ├── bulk-dsm\          R_*.zip (118 AHN3 DSM tiles)
│   │   ├── elevation-dsm\     native.vrt, manifest.json
│   │   └── svf\  svf-bulk\  svf-identity\   1 SVF tile each
│   ├── boundary\              zeeland-rd.gpkg, source.json
│   └── sources\
│       ├── lgn2018\           LGN2018.zip, source.json
│       ├── svf-nl-3\          SVF_r*.tif (116), manifest.json, validation.json
│       └── wind\              zeeland-wind.gpkg
├── zeeland-tiles\
│   ├── inputs\                bowen_zeeland_lgn2018_1m.tif, vegetation_zeeland_lgn2018_1m.tif
│   ├── pilot-5600-hours\      4-tile pilot (reference for the tests)
│   └── zeeland-5600-hours\    the published Zeeland map
├── server\                    map.qgz, starting-map.qgz, styles\, zeeland-5600-hours*.vrt (+ .ovr), sessions\
├── validation\                comparison results per run
└── json\  pet\  raster\  shadow-maps\  uhi\  wind\  (only .gitkeep)
```
 
> **Note:** the `.gitkeep` files are empty, so they are not in the download. Create them yourself, from the repo root:
>
> ```powershell
> "json","pet","raster","shadow-maps","uhi","wind" | ForEach-Object { New-Item -ItemType Directory -Force "data\$_" | Out-Null; New-Item -ItemType File -Force "data\$_\.gitkeep" | Out-Null }
> ```
>
> They usually come with the clone already. This command only adds the ones that are missing and leaves the rest as they are.
 
**Check the total size** (should print 63.2 GB):
 
```powershell
"{0:N1} GB" -f ((Get-ChildItem data -Recurse -File | Measure-Object Length -Sum).Sum/1GB)
```
 
**Check the key files** (every line should say `True`):
 
```powershell
"data\zeeland\acquisition-20261005\elevation-dsm\native.vrt","data\zeeland\sources\svf-nl-3\manifest.json","data\zeeland\sources\lgn2018\LGN2018.zip","data\zeeland\boundary\zeeland-rd.gpkg","data\zeeland\sources\wind\zeeland-wind.gpkg","data\zeeland-tiles\inputs\bowen_zeeland_lgn2018_1m.tif","data\zeeland-tiles\inputs\vegetation_zeeland_lgn2018_1m.tif","data\zeeland-tiles\zeeland-5600-hours\pet.vrt","data\server\map.qgz","data\server\styles\new-default.qml" | ForEach-Object { "{0,-65} {1}" -f $_, (Test-Path $_) }
```
 
**Check the tile counts:**
 
```powershell
(Get-ChildItem data\zeeland\acquisition-20261005\bulk-dsm -File).Count            # 118
(Get-ChildItem data\zeeland\sources\svf-nl-3 -Filter *.tif).Count                  # 116
(Get-ChildItem data\zeeland-tiles\zeeland-5600-hours\tiles -Filter *.tif).Count    # 120
```
 
## 3. Run the existing project
 
1. Start Docker Desktop and wait until the engine is running.
2. Build and start the containers (the first build takes a while):
 
    ```powershell
    docker compose up -d --build
    docker compose ps
    ```
 
    All five must say `Up`: `nginx`, `qgis-server`, `qgis`, `backend`, `frontend`.
 
3. Check that the container sees the data:
 
    ```powershell
    docker compose exec -T qgis ogrinfo -so /data/zeeland/sources/wind/zeeland-wind.gpkg wind_zeeland_land_candidate | Select-String "Feature Count"
    docker compose exec -T qgis python3 -c "import json;print(json.load(open('/data/zeeland-tiles/zeeland-5600-hours/report.json'))['summary'])"
    ```
 
    Expected: `Feature Count: 52690`, and a summary with `'tiles_done': '120/120'` and `'supported_km2': 1815.83`.
 
4. Open <http://localhost:5173> in a **new private window**. It shows the published Zeeland map (`zeeland-5600-hours`).
 
**If the map stays empty:**
 
```powershell
docker compose restart qgis-server nginx
docker compose exec -T qgis python3 /app/tools/publish_pet_map.py /data/zeeland-tiles/zeeland-5600-hours/pet.vrt
```
 
Then open a new private window again. Map tiles giving `500` errors with `Name or service not known` in `docker compose logs backend` means `nginx` is not running: `docker compose up -d nginx`.
 
**To stop everything:** `docker compose down`
 
## 4. Start a new Zeeland run and report the time
 
A full run calculates all 120 tiles of 5.6 × 5.6 km at 1 m. On the reference laptop it took **1 h 43 min**.
 
**Before you start**
 
- Plug in the laptop and close heavy programs.
- Stop the laptop from sleeping, also with the lid closed (run in PowerShell as administrator):
 
    ```powershell
    powercfg /change standby-timeout-ac 0
    powercfg /setacvalueindex SCHEME_CURRENT SUB_BUTTONS LIDACTION 0
    powercfg /setactive SCHEME_CURRENT
    ```
 
- Optional: a 4-tile pilot first (about 4 minutes) to check that everything works:
 
    ```powershell
    docker compose exec -T qgis python3 /app/tools/generate_pet_map.py --resolution 1 --tile-m 5600 --halo-m 0 --bbox "30000,382550,41200,393750" --out /data/zeeland-tiles/pilot-5600-<yourname>
    ```
 
**Start the full run** (replace `<yourname>`, always a new folder name):
 
```powershell
docker compose exec -T qgis python3 /app/tools/generate_pet_map.py --resolution 1 --tile-m 5600 --halo-m 0 --out /data/zeeland-tiles/zeeland-5600-<yourname>
```
 
It prints one line per finished tile and a summary at the end. If it is interrupted (laptop died, window closed), run the **same command** again: it continues from the last finished tile.
 
**After the run**, print the summary and your laptop's specs:
 
```powershell
docker compose exec -T qgis python3 -c "import json;print(json.load(open('/data/zeeland-tiles/zeeland-5600-<yourname>/report.json'))['summary'])"
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
"{0:N0} GB RAM" -f ((Get-CimInstance Win32_ComputerSystem).TotalPhysicalMemory/1GB)
Get-PhysicalDisk | Select-Object FriendlyName, MediaType
docker info --format "Docker: {{.NCPU}} CPUs, {{.MemTotal}} bytes memory"
```
 
**Report back** with one row in this table (`seconds` and `peak_memory_mib` come from the summary):

 
## 5. Testing
 
`compare_pet.py` exits with code 1 when the two maps differ, so Docker then shows a "Debug this Compose error with Gordon" line. That line alone is not an error; read the numbers.
 
**5.1 Unit tests** (no data, under a minute):
 
```powershell
docker exec -w /app qgis python3 -m pytest tests/test_pet_formulas.py tests/test_reference_comparison.py tests/test_tree_update.py -v
```
 
Expected: all tests `passed`. `test_pet_map_regression.py` and `test_wind_pipeline.py` are skipped because their reference data is not in this data folder.
 
**5.2 Pilot reproducibility** (about 4 minutes): recalculate the pilot and compare it with the one in the data folder.
 
```powershell
docker compose exec -T qgis python3 /app/tools/generate_pet_map.py --resolution 1 --tile-m 5600 --halo-m 0 --bbox "30000,382550,41200,393750" --out /data/zeeland-tiles/pilot-5600-test
docker compose exec -T qgis python3 /app/tools/compare_pet.py /data/zeeland-tiles/pilot-5600-test/pet.vrt /data/zeeland-tiles/pilot-5600-hours/pet.vrt
```
 
Expected: `"different_values": 0`, `"valid_in_one_only": 0`, `"max_abs_difference": 0.0`.
 
**5.3 Full-run reproducibility** (after section 4): compare your run with the published one.
 
```powershell
docker compose exec -T qgis python3 /app/tools/compare_pet.py /data/zeeland-tiles/zeeland-5600-<yourname>/pet.vrt /data/zeeland-tiles/zeeland-5600-hours/pet.vrt
```
 
Expected: the same as 5.2 (identical maps). Takes 5–20 minutes and prints nothing until it is done.
 
**5.4 Comparison with the official maps** (needs internet):
 
```powershell
docker compose exec -T qgis python3 /app/tools/compare_hittestresskaart.py --pet /data/zeeland-tiles/zeeland-5600-hours/pet.vrt
```
 
It samples 200 points (seed 42) and saves `points.csv` and `summary.json` to `data\validation\zeeland-5600-hours-seed42-n200\`. Expected values in the `all` row:
 
| Reference map | n | Bias (°C) | Mean absolute difference (°C) | RMSE (°C) | r | Within 1 °C | Within 2 °C |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Dataportaal Hittestresskaart (`rasters:geokma_httstrkrtrst`) | 179 | −2.41 | 2.75 | 3.46 | 0.365 | 29.6% | 49.7% |
| TAUW 2023 (`klimaat:Hittestress_1_juli_2015`) | 178 | −6.92 | 6.95 | 7.20 | 0.342 | 0.6% | 1.7% |
 
Run the same command with `--pet /data/zeeland-tiles/zeeland-5600-<yourname>/pet.vrt`: if 5.3 showed identical maps, the numbers are the same.
 