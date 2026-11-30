# Line 3 (Línea 3)

Data of Line 3 of the Anillo Project (ATE250063).

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24686761.svg)](https://doi.org/10.5281/zenodo.24686761)

This folder contains two Excel datasets of meteorological and agroclimatic observations used for irrigation modelling and crop-climate analysis, plus a web page summarising the line (`index.html`).

## Files

| File | Description |
|------|-------------|
| `Datos_Catemito_2019_2026.xlsx` | Daily agroclimatic record of the Catemito UST weather station, 2019-01-01 to 2026-10-04. |
| `Datos ambientales modelo riego CTE radiacion total.xlsx` | Hourly environmental inputs for the irrigation model, split by season (one sheet per season). |
| `index.html` | Web page summarising Line 3. |

---

## 1. `Datos_Catemito_2019_2026.xlsx`

- **Sheet:** `Table` (single sheet)
- **Temporal resolution:** daily
- **Period:** 2019-01-01 to 2026-10-04
- **Records:** 2,834 rows, one per day, with no empty cells
- **Station:** Catemito UST (single station)

| Variable | Description | Unit | Observed range |
|----------|-------------|------|----------------|
| `Estacion` | Weather station name (always `Catemito UST`). | text | – |
| `Fecha` | Date of the observation. | date (YYYY-MM-DD) | 2019-01-01 – 2026-10-04 |
| `MaxTem` | Daily maximum air temperature. | °C | 6.4 – 36.7 |
| `MinTem` | Daily minimum air temperature. | °C | −3.9 – 17.5 |
| `Pp` | Daily accumulated precipitation. | mm | 0 – 112 |
| `GradosDia` | Growing degree days accumulated during the day. | °C·day | 0 – 16.9 |
| `MAX_Radiacion` | Daily maximum solar radiation. | W/m² | 0 – 1321 |
| `ET0` | Daily reference evapotranspiration. | mm/day | 0.44 – 9.99 |
| `Horas_Frio` | Chill hours accumulated during the day. | h | 0 – 24 |

---

## 2. `Datos ambientales modelo riego CTE radiacion total.xlsx`

- **Temporal resolution:** hourly
- **Structure:** one sheet per season; each row is one hour.

| Sheet | Season | Hourly records |
|-------|--------|----------------|
| `Invierno 2025` | Winter 2025 | 2,207 |
| `Primavera 2025` | Spring 2025 | 2,087 |
| `Verano 2026` | Summer 2026 | 2,136 |
| `Otoño 2026` | Autumn 2026 | 2,209 |

All sheets share the same columns:

| Variable | Description | Unit | Observed range (all sheets) |
|----------|-------------|------|-----------------------------|
| `Fecha Hora` | Hour counter within the season, starting at 1 for the first hour of the sheet (it is a sequential index, not a timestamp). | integer (h) | 1 – 2209 |
| `Temp. promedio aire` | Mean air temperature over the hour. | °C | −1.5 – 34.6 |
| `Precipitación horaria` | Precipitation accumulated during the hour. | mm | 0 – 8 |
| `Humed. rel. promedio` | Mean relative air humidity over the hour. | % | 16.5 – 97.5 |
| `Radiación solar máx.` | Maximum solar radiation during the hour. | W/m² | 0 – 1152.8 |
| `Veloc. máx. viento` | Maximum wind speed during the hour. | m/s | 0 – 4.5 |
| `LAI` | Leaf Area Index of the crop. Column reserved for the irrigation model; **currently empty in all sheets**. | m²/m² | – |

### Notes

- **Missing values:** some hours in the temperature, precipitation, humidity and wind columns are stored as non-numeric entries (text markers) instead of numbers: 12 in Winter 2025, 88 in Summer 2026 and 1 in Autumn 2026. Radiation has no gaps. Treat these entries as missing data when processing.
- The `Primavera 2025` sheet contains an additional unnamed, empty eighth column with no data.
- Column names are kept in Spanish, exactly as in the original files.
- The same meteorological variables appear in both files at different resolutions (hourly vs. daily); they come from different files and are not guaranteed to be derived from one another.

## Language and units

Variable names are in Spanish as in the source spreadsheets. Units are not stored in the Excel files; those listed above were inferred from the variable names and the observed values (standard weather-station conventions) and should be confirmed by the data owners before publication.

## Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24686761.svg)](https://doi.org/10.5281/zenodo.24686761)

DOI: [10.5281/zenodo.24686761](https://doi.org/10.5281/zenodo.24686761)
