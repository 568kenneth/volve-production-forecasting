# Data

The raw data file is **not stored in this repository**. Download it from the original source and place it in this folder.

## Source

Equinor **Volve** field dataset (North Sea, Norway), published by Equinor for research and education.
Licence: CC BY-NC-SA 4.0. The data must be attributed to its owners, used non-commercially and not resold. Full text in `VOLVE_DATA_LICENCE.txt` at the top of this repository.

## What the notebook expects

- File name: `Volve_production_data.xlsx` (placed in this `data/` folder)
- Sheet used: `Daily Production Data`
- The workbook also has a `Monthly Production Data` sheet, which this project does not use.

## Columns used (daily sheet)

`DATEPRD`, `NPD_WELL_BORE_NAME`, `ON_STREAM_HRS`, `AVG_DOWNHOLE_PRESSURE`, `AVG_DOWNHOLE_TEMPERATURE`, `AVG_DP_TUBING`, `AVG_ANNULUS_PRESS`, `AVG_CHOKE_SIZE_P`, `AVG_WHP_P`, `AVG_WHT_P`, `DP_CHOKE_SIZE`, `BORE_OIL_VOL`, `BORE_GAS_VOL`, `BORE_WAT_VOL`, `BORE_WI_VOL`, `FLOW_KIND`, `WELL_TYPE`

## Units

Units are not stored in the sheet. The notebook assumes the usual Norwegian-shelf units: volumes in Sm3/day, pressures in bar, temperatures in degrees C, choke opening in %.
