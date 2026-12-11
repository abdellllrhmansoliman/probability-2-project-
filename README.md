# Fuel Prices in Île-de-France

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Status](https://img.shields.io/badge/status-complete-brightgreen)

A statistical analysis of E10 petrol prices across 711 stations in Île-de-France, based on official French open data for 24–30 November 2025. The project draws a random sample without replacement, checks that it represents the population, estimates the typical price with a confidence interval, and measures how much more expensive motorway stations are.

## Key findings

| Finding | Value |
| --- | --- |
| Stations in the study population | 711 (673 off-motorway, 38 motorway) |
| Off-motorway mean price (sample estimate) | €1.7324 per litre, 95% CI €1.7215 to €1.7433 |
| Motorway mean price (all 38 stations) | €1.8067 per litre |
| Motorway premium | €0.0744 per litre, 95% CI €0.0634 to €0.0853 |
| Extra cost for a 50-litre tank | €3.72, 95% CI €3.17 to €4.26 |
| Weighted overall mean (estimate vs. true) | €1.7364 vs. €1.7333 per litre |

In short: filling up on a motorway in Île-de-France cost about €0.074 more per litre than filling up off it, and a 120-station sample was enough to show this with a narrow margin of error.

## Data

- **Source:** Government of France, [official fuel-price open data](https://www.prix-carburants.gouv.fr/rubrique/opendata/).
- **Original archive:** [2025 annual ZIP](https://donnees.roulez-eco.fr/opendata/annee/2025), file `PrixCarburants_annuel_2025.xml`.
- **Study population:** the supplied `fuel_population_711.csv` is an extract from that archive. It holds E10 prices in Île-de-France (postal prefixes 75, 77, 78, 91, 92, 93, 94, 95), positive prices updated during 24–30 November 2025, keeping the last eligible update per station.

| Column | Meaning |
| --- | --- |
| `StationID` | Unique station identifier |
| `PostalCode` | Station postal code |
| `StationType` | `Motorway` or `Off motorway` |
| `PriceUpdated` | Timestamp of the station's last price update |
| `PriceEURPerLitre` | E10 price in euros per litre |

## Method

1. **Cleaning and validation.** Keep the three columns used in the analysis and assert no missing values, unique station IDs and strictly positive prices.
2. **Sampling.** Take all 38 motorway stations (a census) and a simple random sample of 120 of the 673 off-motorway stations, drawn without replacement with `random_state=2026`. The combined sample has 158 stations.
3. **Representativeness check.** Compare population and sample with histograms and kernel density estimates.
4. **Descriptive statistics.** Mean, median, spread, quartiles, range, IQR and skewness for each group.
5. **Group difference and weighting.** Weight the two groups by their population shares to correct for the deliberate motorway over-representation.
6. **Outliers.** Flag outliers per group with the 1.5 × IQR rule.
7. **Distribution fit.** Fit a normal model by the method of moments and check it graphically.
8. **Confidence interval.** 95% t-based interval for the off-motorway mean with a finite population correction, then the motorway minus off-motorway difference and its cost for a 50-litre tank.
9. **Cheapest stations.** List the five cheapest stations in each category.

## Repository structure

```
.
├── fuel_prices_analysis.ipynb      # the full analysis, run top to bottom
├── requirements.txt                # Python dependencies
├── data_directiory/                # input data and all generated CSV files
│   └── fuel_population_711.csv     # study population (input)
├── visualiztion/                   # generated figures
├── README.md
└── LICENSE
```

The folder names `data_directiory` and `visualiztion` match the paths used inside the notebook. If you rename them, update the paths in the notebook as well.

## Getting started

### Requirements

- Python 3.9 or later
- `pandas`, `numpy`, `matplotlib`, `scipy`, and Jupyter

### Run the analysis

```bash
git clone <your-repository-url>
cd <your-repository-folder>

python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate
pip install -r requirements.txt

jupyter notebook fuel_prices_analysis.ipynb
```

Place `fuel_population_711.csv` inside `data_directiory/`, make sure the `visualiztion/` folder exists, then run the cells in order. Sampling uses a fixed seed, so you get the same 158 stations on every run.

## Outputs

**Data files** written to `data_directiory/`:

- `clean_population_711.csv`
- `fuel_random_sample_158.csv`
- `descriptive_statistics.csv`
- `fuel_random_sample_no_outliers.csv`
- `clean_population_no_outliers.csv`
- `mom_normal_estimates.csv`
- `offmotorway_confidence_interval.csv`
- `confidence_interval_comparison.csv`

**Figures** written to `visualiztion/`:

- `population_sample_histograms_kde.png`
- `fuel_prices_boxplots.png`
- `price_histograms_by_group.png`
- `normal_distribution_fit.png`
- `confidence_interval_comparison.png`

## Limitations

- The data covers one week (24–30 November 2025), one fuel (E10) and one region (Île-de-France), so the motorway premium should not be read as a national or yearly figure.
- Each price is the last update inside that week, so stations were not priced at the same moment.
- Off-motorway prices have two peaks, around €1.70 and €1.80. A single normal curve describes their centre and spread but not their shape. The confidence interval relies on the sample mean, not on normal prices, so it is not affected.

## License

This project is released under the [MIT License](LICENSE). The underlying price data comes from the French government's open data portal; check its terms of reuse before redistributing the data.