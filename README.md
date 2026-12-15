# The Impact of Food Prices on Health: Diet Affordability & Undernourishment Analysis (Power BI)

## Project Overview
This project models and analyzes six global macroeconomic, labor, and nutrition datasets (FAO, World Bank, and ILO via Our World in Data) covering **2017–2024** to evaluate how food inflation and economic structure influence healthy diet affordability and undernourishment in **Nigeria** compared with five neighboring West and Central African nations (**Ghana, Benin, Niger, Cameroon, and Togo**). Completed as **Week 2** of my Data Analytics Internship at **Amdor Analytics**.

---

## Problem Statement
Evaluating the link between food price inflation and public health required integrating six separate long-format datasets with mismatched historical date ranges (`1991–2025` vs. `2017–2024`) and embedded regional/income summary rows (`OWID_` aggregates and blank country codes) that would otherwise distort country-level averages.

---

## Data Modeling & DAX Architecture
* **Star Schema Design:** Built custom DAX dimension tables (`Dim_Country` and `Dim_Year`) to connect all six fact tables cleanly via one-to-many (`1:*`) relationships while filtering out regional aggregates (`OWID_`) and isolating Nigeria alongside its five regional peers.
* **Core DAX Measures:**
  * `Avg Diet Cost (PPP/Day) = AVERAGE('cost-healthy-diet'[Cost of a healthy diet])`
  * `Cannot Afford Diet % = AVERAGE('share-of-population-that-cannot-afford-a-healthy-diet'[Share of the population who cannot afford a healthy diet]) / 100`
  * `Undernourishment % = AVERAGE('prevalence-of-undernourishment'[2.1.1 prevalence of undernourishment - Value (percent)]) / 100`
  * `Food Price Anomaly (IFPA) = AVERAGE('food-price-anomalies'[Indicator of Food Price Anomalies (IFPA), by Consumer Food Price Index])`
  * `Nigeria Diet Cost Surge %` — Multi-year variance calculating Nigeria's `+69.8%` cost increase between 2017 and 2024.

---

## Key Insights Achieved (2017–2024)
* **Surging Healthy Diet Costs & Unaffordability:** The daily cost of a healthy diet in Nigeria rose **+69.8%**, climbing from **$2.78 PPP/day (2017)** to **$4.72 PPP/day (2024)**—leaving **79.3%** of the population unable to afford a nutritious diet.
* **Diverging Regional Hunger Trajectories:** While neighbors like Togo cut undernourishment in half (from `22.1%` to `10.2%`) and Ghana reduced it to `6.4%`, **Nigeria's prevalence of undernourishment nearly doubled from 11.7% to 22.2%**—the highest in the sub-region.
* **Food Price Volatility & Economic Exposure:** Nigeria recorded the sharpest 2024 food price anomaly (**1.55 IFPA** vs. a **0.42** regional average) alongside a declining agricultural workforce share (**34.1%**, down `5.6 percentage points` since 2017, compared to `73.5%` in Niger), leaving a larger share of households exposed to market price shocks.

---

## Evidence-Based Policy Recommendations
1. **Stabilize Food Supply Chains:** Expand rural feeder roads, cold-storage hubs, and post-harvest loss reduction to curb Nigeria's `1.55 IFPA` price volatility and `+69.8%` diet cost surge.
2. **Targeted Nutrition Safety Nets:** Deploy conditional cash transfers and nutrient-dense food vouchers (fruits, legumes, proteins) for vulnerable households among the `79.3%` unable to afford a healthy diet.
3. **Boost Agricultural Productivity:** Reverse Nigeria's declining farm employment share (`34.1%`) by subsidizing climate-resilient seeds, irrigation, and smallholder credit—emulating Benin's affordability progress (`53.4%`).
4. **Expand School & Maternal Feeding:** Scale fortified school feeding and community nutrition programs to directly reverse Nigeria's `22.2%` undernourishment rate.

---

## Repository Contents
* `datasets/` — Six OWID CSV files (FAO, World Bank, ILO) and the accompanying Data Dictionary.
* `powerbi/` — Interactive `.pbix` Power BI report file with Star Schema model.
* `images/` — High-resolution screenshots of both dashboard pages.
