# DEEPBLUEx2 STAC catalog for the ESA Project Results Repository

Self-contained STAC catalog of the DEEPBLUEx2 project outputs and their EO inputs,
prepared for publication in the ESA Project Results Repository (https://eoresults.esa.int).

## Use cases

The catalog has one folder per use case, each split into the EO data the use case takes
as input and the products DEEPBLUEx2 computes for it.

### Use case 1 - Barents Sea (`use-case-1/`, AOI1)

8-48°E, 61-82°N; May to July 2026, daily.

| Folder | Collection | Content |
|---|---|---|
| `uc1-eo-inputs` | `deepbluex2-eo-data-bottomt` | sea bottom temperature, daily GeoTIFF |
| | `deepbluex2-eo-data-chl` | chlorophyll-a, daily GeoTIFF |
| | `deepbluex2-eo-data-siconc` | sea ice concentration, daily GeoTIFF |
| | `deepbluex2-eo-data-thetao` | sea water temperature, daily GeoTIFF |
| | `deepbluex2-eo-data-vhm0` | significant wave height, daily GeoTIFF |
| `uc1-project-outputs` | `deepbluex2-cpue-productivity` | catch per unit effort with its wave and sea ice inputs, daily |
| | `deepbluex2-cod-trawling` | cod trawling events, daily GeoJSON |
| | `deepbluex2-uc1-fishing-trips` | fishing trip tracks per 30-day period, zipped shapefile |
| | `deepbluex2-uc1-daily-metrics` | fleet activity metrics, CSV tables and charts |

### Use case 2 - South Africa (`use-case-2/`, AOI2)

16.5-27°E, 35.6-29.5°S; July to October 2026, daily.

| Folder | Collection | Content |
|---|---|---|
| `uc2-eo-inputs` | `deepbluex2-uc2-eo-data-hydro` | surface currents, NetCDF time series |
| | `deepbluex2-uc2-eo-data-wave` | waves, NetCDF time series |
| `uc2-project-outputs` | `deepbluex2-risk-maps-uc2` | risk score, daily GeoTIFF |
| | `deepbluex2-suitability` | suitability score, daily GeoTIFF |
| | `deepbluex2-novelty` | novelty score, daily GeoTIFF |

### Use case 3 - Azores (`use-case-3/`, AOI3)

34-22°W, 35-40°N; 2023 to 2025. No EO inputs yet.

| Folder | Collection | Content |
|---|---|---|
| `uc3-project-outputs` | `deepbluex2-pole-and-line` | pole-and-line fishing events, GeoJSON |
| | `deepbluex2-uc3-fishing-trips` | fishing trip tracks, zipped shapefile |
| | `deepbluex2-uc3-daily-metrics` | fleet activity metrics, CSV tables and charts |

### Use case 4 - Brittany (`use-case-4/`, AOI4, AOI5 and AOI6)

5.6-1.4°W, 46.4-49.7°N; EO inputs 2016 to 2025, products 2021 to 2025.

| Folder | Collection | Content |
|---|---|---|
| `uc4-eo-inputs` | `deepbluex2-uc4-eo-data-hydro` | currents, NetCDF time series |
| | `deepbluex2-uc4-eo-data-wave` | waves, NetCDF time series |
| | `deepbluex2-eo-data-wind` | wind, NetCDF time series |
| | `deepbluex2-eo-data-tide` | daily tide metrics, NetCDF time series |
| `uc4-project-outputs` | `deepbluex2-risk-maps-uc4` | risk score, daily GeoTIFF per AOI |
| | `deepbluex2-uc4-daily-metrics` | response curves of the metrics per AOI, CSV tables and charts |
| | `deepbluex2-extreme-analysis` | extreme event analysis per AOI, tables, charts and NetCDF |

## Layout

```
catalog.json                                       root, one child per use case
use-case-1/catalog.json                            use case
use-case-1/uc1-eo-inputs/catalog.json              EO inputs of the use case
use-case-1/uc1-project-outputs/catalog.json        products of the use case
use-case-1/uc1-.../<collection id>/collection.json a dataset
.../<collection id>/<item id>/<item id>.json
data/<collection id>/<item id>/<file>              data files (not in git, delivered as a zip)
```

The use-case and inputs/outputs levels are plain STAC catalogs that only group the
collections. Only the collections (`deepbluex2-*`) hold items and are meant for PRR ingestion.

Asset hrefs are relative paths from each item to its file under `data/`, so
`data/<collection id>/` corresponds to `/d/<collection id>/` in PRR storage.

