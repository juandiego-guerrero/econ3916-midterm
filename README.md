# Does political stability raise inflation?
## ECON 3916 midterm project, Juan Diego Guerrero. Political stability and inflation in 18 countries, 1996–2024.

Across 18 countries from 1996 to 2024, how much higher is annual inflation, in percentage points, associated with a one-point drop in political stability (WGI estimate, −2.5 to +2.5), holding GDP per capita, commodity dependence, country and year constant?

## Data
All from the World Bank, downloaded on 2026-11-13, one row per country-year:

data/inflation_worldbank.csv: inflation, consumer prices, annual % (FP.CPI.TOTL.ZG)
data/pol_stability_wgi.csv: political stability estimate, WGI (GOV_WGI_PV.EST)
data/gdp_pc_worldbank.csv: GDP per capita, constant 2015 US$ (NY.GDP.PCAP.KD)
data/commodity_dependence_unctad.csv: fuel, ores and metals, food and agricultural exports, % of merchandise exports (World Bank data, UNCTAD's definition)

## How to run?
Open the notebook in Colab and choose Runtime -> Restrat and run all. The first cell downloads the data from the World Bank; the same files are in data/. Every number in the report is printed by a cell in the notebook.

## Finding

Without controls, a one-point drop in stability goes with inflation 3.82 points higher per year. Comparing each country only with itself, and holding income, commodity dependence and global shocks fixed, it goes with inflation 2.27 points higher (95% CI -0.80 to +5.33, N=416). The sign matches my hypothesis, but with 18 countries the interval includes zero, so the result is suggestive, not established.
