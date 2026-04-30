# UK German Cars Analysis (Q3 2024)

Exploratory and segmentation analysis of UK used-car listings for German brands:
**Audi, BMW, Mercedes-Benz, and Volkswagen**.

The project combines listing-level data, cleans and engineers pricing/depreciation features, and applies clustering to identify **8 customer and market segments** that support sourcing and pricing decisions.

## Project Objective

- Analyse UK used-car market patterns for German brands.
- Quantify depreciation drivers (age, mileage, fuel efficiency, engine size, price-per-mile).
- Identify distinct customer/market groups with unsupervised learning.
- Produce visuals and recommendations for inventory and pricing strategy.

## Dataset

Raw CSV files are in `datasets/raw/`:

- `audi.csv`
- `bmw.csv`
- `merc.csv`
- `cclass.csv` (mapped into Mercedes)
- `vw.csv`

Other CSV files in the folder are currently not used by the notebook.

Approximate scale used in analysis:

- Combined data: **53,624** listings
- Cleaned analysis set: **48,972** listings

## Notebook

Main notebook:

- `notebooks/uk_german_car_analysis.ipynb`

Workflow covered inside the notebook:

1. Setup and data loading
2. Data cleaning and feature engineering
3. Exploratory data analysis
4. Depreciation analysis
5. K-Means clustering into 8 segments
6. Segment dashboard and PCA projection
7. Brand deep dive
8. Market insights and sourcing recommendations
9. Segment characteristic heatmap
10. Key findings and conclusions

## Segment Outputs

The analysis labels 8 segments:

- Budget Daily Drivers
- Ageing High-Mileage Fleet
- Efficiency-Focused Commuters
- Family Mid-Range Buyers
- Performance Enthusiasts
- Premium Executive Seekers
- Near-New Aspirational Buyers
- Luxury Low-Mileage Collectors

## Visual Artifacts

When the notebook is run, it saves charts such as:

- `eda_overview.png`
- `depreciation_analysis.png`
- `segment_dashboard.png`
- `segment_pca.png`
- `brand_deepdive.png`
- `segment_heatmap.png`

## Environment Setup

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

## How to Run

The notebook currently reads files using relative names like `pd.read_csv('audi.csv')`.
Because the CSVs are in `datasets/raw/`, run Jupyter from that directory and open the notebook via relative path:

```bash
cd datasets/raw
jupyter notebook ../../notebooks/uk_german_car_analysis.ipynb
```

This avoids path errors without changing notebook code.

## Notes

- Results are based on listing data and reflect marketplace patterns, not confirmed transaction prices.
- Data cleaning choices (outlier caps, year filtering) are documented in the notebook and materially influence results.
