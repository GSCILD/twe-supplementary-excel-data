# TWE Supplementary Excel Data

This repository contains cleaned Excel materials for the revised manuscript entitled “Zone-Based Trade Facilitation and Capital-Goods Exports: Evidence, Data Readiness and Identification Limits from China”.

## Important data statement

These files are a **policy-coding and data-readiness package**, not a completed city-level estimation sample. The city export, city GDP, population, FDI, digital-finance and source-record columns are empty for all listed cities. They must not be described as observed city-level panel data or used to claim city-level difference-in-differences results.

## Contents

### `01_政策编码与对照组清单`
Curated policy-coding files:
- `TWE_FINAL_Supplementary_Data_Complete (8).xlsx`
- `TWE_FINAL_V3_Supplementary_Data_Complete.xlsx`

Main sheets include the 165 treated CPZ cities, 145 comparison cities, staggered DID coding, partial concurrent-policy variables, verified national Comtrade data, and empty city/firm collection templates.

### `02_宏观控制与价格平减`
Curated macro-control files:
- `TWE_Supplementary_Public_Data_and_Controls (4).xlsx`
- `TWE_FINAL_V2_Supplementary_Public_Data.xlsx`

Main sheets include the 39 national product-year observations, CPI-U deflation, USD/CNY exchange rate, world and China GDP growth, China total exports, power-equipment export share and cumulative PFTZ counts.

### `03_说明与复核`
Documentation, cleaning standard, suspected wording log, classification list, file inventory and verification record.

## Cleaning standard

- AI/tool-identification strings were removed from workbook XML metadata and visible text where present.
- Workbook metadata was normalized to the author value “东刘”.
- Cell font color was set to pure black.
- Cell fill was set to pure white.
- Cell values, formulas, sheet names, headers and data structure were preserved.

## Verification

See `03_说明与复核/cleaning_verification.json`. The cleaned set was checked across 18 workbooks and 173,265 cells, with 0 remaining AI/tool traces and 0 style issues.

## Suggested citation note

When using these files, cite the manuscript data availability statement and explicitly note that city-level outcome columns remain empty.
