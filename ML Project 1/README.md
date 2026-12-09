# ML Project 1: Karnataka Livestock Production

This project cleans and explores Karnataka district-wise milk, egg, meat, and wool production data for 2023–24. It includes the source dataset, a cleaned CSV, Jupyter notebooks, and generated charts.

## Files

- `Milk_Egg_Meat_Wool_Production_2023-24.csv` — source data.
- `Milk_Egg_Meat_Wool_2023-24_cleaned.csv` — cleaned district data, excluding the state-total row.
- `dataset_2.ipynb` — data cleaning and preview.
- `datagrap1.ipynb` — top 10 districts by production category.
- `datagraph2.ipynb` — milk production across all districts with the district average.
- `karnataka_livestock_top10_grid.png` — chart from `datagrap1.ipynb`.
- `karnataka_milk_production_all_districts.png` — chart from `datagraph2.ipynb`.

## Run

From this directory, install the notebook dependencies:

```bash
python -m pip install pandas matplotlib
```

Open the notebooks in Jupyter and run `dataset_2.ipynb` first to regenerate the cleaned CSV. Then run `datagrap1.ipynb` and `datagraph2.ipynb`. The notebooks read and write files in the project directory.
