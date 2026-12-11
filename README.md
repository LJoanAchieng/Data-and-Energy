# Data-and-Energy
# Solar Forecast and Battery Decision Model

Forecasting rooftop solar output from weather data, then deciding hour by hour when a home battery should charge or discharge, using real German electricity prices from 2020.

**Author:** [Lynn Achieng] · [Lynnachieng32@gmail.com]

---

## Key results

| Question | Answer |
|---|---|
| How well can solar output be forecast from weather? | Gradient boosting model: MAE 0.341 kW, **39.4% skill over persistence** |
| Does the solar system pay off? | Yes: saves ~699 €/year, **simple payback ~10.7 years** |
| Does a 10 kWh battery pay off? | Not at 2020 prices: saves ~263 €/year, payback ~34 years |
| Best battery size for this household? | Diminishing returns beyond **4–6 kWh** |
| Does smart optimization beat a simple rule? | Only with real-time correction: plan-only optimizer **lost** to the rule (240 € vs 170 €); hybrid controller reached **167 €**, within 1 € of perfect foresight |

---

## Project overview

The project has two stages:

1. **Solar forecast:** predict hourly PV output of a 5 kWp rooftop system from weather data.
2. **Battery decision model:** use the forecast and hourly electricity prices to decide when a 10 kWh home battery should charge or discharge, and measure the financial result.

Site: central Germany (50.72° N, 10.44° E), south-facing panels at 35° tilt. Training year 2019, test year 2020.

---

## Data sources

| Data | Source | Notes |
|---|---|---|
| Hourly weather (irradiance, temperature, cloud cover, wind) | [Open-Meteo Historical Weather API](https://open-meteo.com/) (ERA5 reanalysis) | CC BY 4.0 |
| Hourly PV output, 5 kWp system | [PVGIS](https://re.jrc.ec.europa.eu/pvg_tools/en/), European Commission JRC (satellite-based) | © European Union |
| Day-ahead electricity prices, DE/LU | [SMARD](https://www.smard.de/), Bundesnetzagentur | CC BY 4.0, "Bundesnetzagentur \| SMARD.de" |
| Household demand | Synthetic profile, 4,000 kWh/year | See assumptions |

Using two independent sources (a weather model and satellite data) means the model has to genuinely learn the weather-to-power relationship rather than reverse a formula.

---

## Stage 1: Solar forecast

### Data preparation

- Cleaned both files and checked them against real-world benchmarks: the PV system's specific yield came out at **999 and 1,022 kWh/kWp** for 2019 and 2020, typical for Germany.
- **Found and fixed a one-hour timestamp mismatch.** Open-Meteo labels each hour by its end, PVGIS by its start. Shifting the data and checking correlations showed the best alignment at +1 hour (0.9026 vs 0.8885 unshifted); after relabelling, the correlation peaks symmetrically at zero shift.
- **Avoided data leakage** by excluding PVGIS's plane-of-array irradiance `G(i)`, which PVGIS uses to calculate the target itself.

### Exploration

- Output peaks in spring and summer; April rivals June because cool temperatures raise panel efficiency.
- A scatter plot suggested warm hours produce more power, but this was **confounding** (sunny hours are mostly in summer). Holding sunlight constant (GHI 600–700 W/m²) reversed it: cold hours produced 3.71 kW vs 2.87 kW for warm hours, likely a mix of the temperature effect and a more favourable sun angle on tilted panels in spring.

### Feature engineering (pvlib)

- **Sun position** (elevation, azimuth) at mid-hour
- **Clear-sky irradiance** and **clear-sky index** (actual / clear-sky sunlight), which isolates the cloud effect
- **Plane-of-array irradiance (POA):** sunlight on the tilted panels. This confirmed the sun-angle hypothesis: daytime correlation with PV rose from **0.820 (GHI) to 0.857 (POA)**
- **Cyclical calendar features** (sine/cosine of hour and day of year)

### Models and results (test year 2020, daytime hours)

| Model | MAE (kW) | RMSE (kW) | Skill vs persistence |
|---|---|---|---|
| Persistence (same hour yesterday) | 0.563 | 0.942 | 0% |
| Physics (POA + temperature correction) | 0.392 | 0.584 | 30.4% |
| Gradient boosting (scikit-learn) | **0.341** | **0.558** | **39.4%** |

- Time-based split (train 2019, test 2020) to avoid leakage between neighbouring hours.
- **Permutation importance:** POA dominates (~0.65 kW error increase when shuffled), far ahead of any other feature. Engineered physics features mattered more than calendar features.
- Remaining large errors come mostly from cloud-timing disagreements between the two data sources, not from the model.
- On clear days the ML model slightly underestimates peaks, while the physics model does better, which suggests a hybrid physics + ML model as a next step.

---

## Stage 2: Battery decision model

### Prices and the "duck curve"

2020 day-ahead prices averaged **30.47 €/MWh**, with **298 negative-price hours**, a low of **−83.94 €/MWh** (sunny midday, 21 April) and a high of **200.04 €/MWh** (evening, 21 September). Prices dip at midday when solar floods the market and peak in the evening, so this system produces most when power is cheapest. Prices were converted from German local time to UTC, including the daylight-saving changeover.


### Household economics

Buy price = hourly wholesale price + 0.25 €/kWh for taxes, levies and grid fees (average **0.28 €/kWh**). Exported solar earns a fixed **0.09 €/kWh** feed-in tariff.

| Scenario | Yearly cost | Self-consumption | Self-sufficiency |
|---|---|---|---|
| No solar | 1,132 € | – | – |
| Solar, no battery | 433 € | 25% | 32% |
| Solar + 10 kWh battery (rule-based) | 170 € | 56% | 67% |

Each kWh moved from "exported" to "used later" is worth about 19 cents, which is where nearly all battery value comes from. A back-of-the-envelope check (~1,590 kWh shifted × (0.28 × 0.9 − 0.09)) reproduces the simulated saving of ~260 €.

### Battery sizing

| Capacity (kWh) | Saving (€/yr) | Saving per kWh capacity | Cycles/yr | Simple payback (yrs) |
|---|---|---|---|---|
| 2 | 104 | 51.8 | 272 | 17.4 |
| 4 | 185 | 46.2 | 248 | 19.5 |
| 6 | 233 | 38.9 | 211 | 23.2 |
| 10 | 263 | 26.3 | 143 | 34.3 |
| 15 | 272 | 18.2 | 99 | 49.5 |

Clear diminishing returns: going from 2 to 4 kWh adds 81 €/year, from 10 to 15 kWh only 9 €. The knee at 4–6 kWh matches the industry rule of thumb of ~1 kWh per 1,000 kWh of annual demand. The battery is limited from both sides: in winter there's no surplus to fill it, and in midsummer the nights are too short to empty it, so April and September see the most cycles. For a 4 kWh battery to pay back within 12 years, it would need to cost roughly **555 €/kWh** installed.

### Optimization vs simple rules

A daily **linear program** (SciPy, HiGHS solver) plans charging using the solar forecast and known day-ahead prices.

| Strategy | Yearly cost | Saving vs no battery |
|---|---|---|
| Rule-based (charge on surplus, discharge on deficit) | 170 € | 263 € |
| Optimizer following its plan blindly | 240 € | 193 € |
| Optimizer with perfect foresight (benchmark) | 166 € | 266 € |
| **Hybrid: plan + real-time correction** | **167 €** | **266 €** |

- Following a forecast-based plan rigidly **lost to the simple rule**: forecast errors cost ~74 €/year.
- A hybrid controller (store actual surplus, but keep the plan's deliberate grid-charging and hold-back decisions) cut that loss to ~1 €.
- Even with perfect foresight, planning only adds ~4 €/year over the rule under this tariff, because the wholesale price spread (~2 ct/kWh) is small compared with the value of self-consumption (~19 ct/kWh).

---

## Assumptions and limitations

- The forecast uses **actual** historical weather; in real use, a weather forecast would add its own error.
- The household demand profile is synthetic; a measured profile would be a natural improvement.
- Costs (PV 7,500 €, battery 900 €/kWh) are rough 2020 estimates; real small batteries cost more per kWh because of fixed installation costs. Payback figures are simple paybacks (no interest, degradation or price changes).
- Battery: 5 kW power, 90% round-trip efficiency, no degradation modelled.
- One location and one year of test data.

---

## How to run

1. Download the three data files (see Data sources) for 2019–2020; PV settings: 5 kWp, 35° slope, 0° azimuth (PVGIS convention), 14% losses.
2. Install dependencies: `pip install pandas numpy matplotlib scikit-learn scipy pvlib`
3. Run the notebook top to bottom, adjusting file paths at the top.

## Repository structure

```
├── solar_battery_model.ipynb   # full analysis
├── images/                     # charts used in this README
└── README.md
```

## Next steps

- Test with 2022 prices, when volatility was much higher
- Hybrid physics + ML forecast to fix underestimated clear-sky peaks
- Measured household load profile and battery degradation
- Feed real weather forecasts instead of historical weather
