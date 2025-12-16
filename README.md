# Frost and Freeze Risk Assessment for Strawberry Production  
**Plant City, Florida (USC00087205)**

## By: Nathan Makowski

## Overview
This project evaluates the climatological risk of **frost** and **freeze** events for strawberry production in **Plant City, Florida**, and explores whether these cold events are related to large-scale climate variability associated with the **El Niño–Southern Oscillation (ENSO)**.

The analysis is intended as a first step toward developing a **frost risk model** to support agricultural decision-making, particularly during the critical growing season from **October through January**.

---

## Objectives
1. **Quantify climatological risk**  
   - Compute the mean number of frost (≤32°F) and freeze (≤28°F) days per month during the strawberry growing season.
   - Use the 1991–2020 climatological reference period.

2. **Explore seasonal predictability**  
   - Assess relationships between monthly freeze occurrence and ENSO-related SST anomalies.
   - Identify which Niño region (NINO1+2, NINO3, NINO4, NINO3.4) is most strongly correlated with freeze frequency.

---

## Data Sources

### 1. Surface Temperature
- **Dataset:** GHCN-Daily (NOAA)
- **Station:** USC00087205 (Plant City, FL)
- **Variable:** Daily minimum temperature (TMIN)
- **Units:** Converted from tenths of °C to °F
- **Period:** 1991–2020

### 2. ENSO Indices
- **Source:** NOAA Climate Prediction Center (CPC)
- **File:** `sstoi.indices`
- **Variables:** Monthly SST anomalies for
  - NINO1+2  
  - NINO3  
  - NINO4  
  - NINO3.4  

---

## Methodology

### Frost and Freeze Risk
- Daily minimum temperatures were classified as:
  - **Frost:** Tmin ≤ 32°F
  - **Freeze:** Tmin ≤ 28°F
- Counts were aggregated to monthly totals.
- Monthly climatological means were calculated over 1991–2020.
- Analysis focused on **October, November, December, and January**.

### ENSO Relationship
- Monthly freeze-day counts were paired with ENSO SST anomalies.
- Only cold-season months (Oct–Jan) were retained.
- **Pearson correlation coefficients** were computed between freeze frequency and each ENSO index.
- The ENSO region with the **largest absolute correlation** was identified.

---

## Key Results

### Mean Monthly Risk (1991–2020)

| Month     | Mean Frost Days (≤32°F) | Mean Freeze Days (≤28°F) |
|-----------|--------------------------|--------------------------|
| October   | 0.00                     | 0.00                     |
| November  | 0.03                     | 0.00                     |
| December  | 0.60                     | 0.17                     |
| January   | 1.87                     | 0.50                     |

- January represents the highest climatological risk for damaging cold events.
- October is effectively risk-free from a temperature standpoint.

### ENSO Correlation with Freeze Events
- The **NINO1+2** SST anomaly exhibited the highest absolute correlation with monthly freeze days.
- All correlations were weak, indicating that ENSO provides limited predictive skill for freeze events at this site.

---

## Interpretation
- Freeze events in central Florida are **rare** and primarily driven by **synoptic-scale atmospheric patterns** (e.g., Arctic air intrusions and radiational cooling).
- ENSO may modestly influence background winter conditions but should not be used alone for freeze prediction.
- Operational freeze protection should rely on **medium-range weather forecasts**, with ENSO serving only as seasonal context.

---

## Potential Extensions
- Condition frost/freeze probabilities on ENSO phase (El Niño vs. La Niña).
- Incorporate additional climate modes (e.g., NAO, AO, PNA).
- Develop probabilistic or logistic regression models for freeze occurrence.
- Translate results into a grower-focused decision support tool.

---

## Requirements
- Python 3.x
- `pandas`
- `numpy`
- Internet access for NOAA CPC ENSO data

---

## Author / Course Context
Prepared as part of an applied climatology workflow inspired by **ATMS 523** methods, focusing on agricultural risk and climate variability.

## License
[![License](https://img.shields.io/badge/License-View-blue.svg)](./LICENSE)
