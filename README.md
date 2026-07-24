# Clinical & Public Health Data Analytics

A set of applied notebooks covering hypothesis testing, regression, tree-based classification, and dimensionality reduction on public-health and business tabular datasets. Each notebook goes from raw data to a plain-language interpretation of the result, not just a fitted model.

## Notebooks

| # | Notebook | Task | Key result |
|---|----------|------|------------|
| 1 | [`01_identifying_predictors_and_outcomes.ipynb`](notebooks/01_identifying_predictors_and_outcomes.ipynb) | Identify the predictor (X) and outcome (Y) variable in five short epidemiology/public-health case studies | Five worked examples, e.g. age distribution → CVD mortality, drug dosage → cholesterol |
| 2 | [`02_tuition_vs_salary_hypothesis_testing.ipynb`](notebooks/02_tuition_vs_salary_hypothesis_testing.ipynb) | Does higher yearly tuition predict higher mid-career salary across 10 schools? | Full sample: r = -0.146, p = 0.687 (not significant). Excluding two $0-tuition military academies: r = -0.714, p = 0.047 |
| 3 | [`03_life_expectancy_regression_analysis.ipynb`](notebooks/03_life_expectancy_regression_analysis.ipynb) | Linear regression of life expectancy on birth year; prediction and outlier analysis | r = 0.961, R² = 0.924, p < 0.0001; outlier flagged via both z-score and IQR |
| 4 | [`04_wholesale_customer_channel_classification.ipynb`](notebooks/04_wholesale_customer_channel_classification.ipynb) | Classify wholesale customers as Hotel/Restaurant/Cafe vs. Retail from purchasing behavior; XGBoost vs. Random Forest, default vs. tuned | All four model variants converge to 93.18% accuracy; tuning gives only marginal ROC-AUC lift |
| 5 | [`05_pca_vs_autoencoder_dimensionality_reduction.ipynb`](notebooks/05_pca_vs_autoencoder_dimensionality_reduction.ipynb) | Correlation analysis + dimensionality reduction (PCA vs. a PyTorch autoencoder) on an 18-feature vehicle-silhouette dataset, evaluated via downstream Random Forest classification | PCA (18→7 dims, 96.2% variance retained): 89.94% test accuracy vs. autoencoder (18→8 dims): 86.98% |

## Structure

```
notebooks/   sanitized, already-executed Jupyter notebooks (outputs included)
data/        expected location for the input CSVs (not tracked — see below)
```

## Data

The notebooks read from a local `data/` folder:

- `data/Wholesale customers data.csv` — wholesale distributor purchasing records (Hotel/Restaurant/Cafe vs. Retail channel)
- `data/pca.csv` — 18-feature vehicle-silhouette dataset (car / bus / van classes)

These files aren't included in the repo. Point `file_path` in the relevant notebook cell at your own copy, or drop the files into a local `data/` folder to match the existing paths.

## Setup

```bash
pip install -r requirements.txt
jupyter lab
```

## License

MIT — see [LICENSE](LICENSE).
