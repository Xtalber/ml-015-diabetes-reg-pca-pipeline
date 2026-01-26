# Diabetes Progression — PCA Dimensionality Pipeline

Clinical Prognosis: Principal Component Analysis feature compression before classification/regression on the Diabetes Progression dataset.

## Architecture

`data_loader.py` -> `eda.py` -> `preprocessing.py` -> `train.py` -> `reports/metrics.json`

## Actual Performance Metrics (`ExtraTrees`)

| Model | Metrics |
|---|---|
| Ridge | rmse=53.6878, mae=42.9133, r2=0.456 |
| RandomForest | rmse=52.3047, mae=42.2702, r2=0.4836 |
| ExtraTrees | rmse=52.2378, mae=42.0208, r2=0.485 |
| HistGradientBoosting | rmse=55.1613, mae=43.2197, r2=0.4257 |

## Visualizations

- ![EDA](reports/figures/eda_target.png)
- ![Evaluation](reports/figures/eval_metrics.png)

## Installation & Usage

```bash
pip install -r requirements.txt
python -m src.main
pytest -v
```

## Limitations & Future Improvements

- Trained on a static public benchmark dataset; production deployment requires drift monitoring and hyperparameter search.

## AI-Assisted Development & Timeline Disclosure

This project was generated with AI assistance in **December 2026**. All metrics were computed directly from the real dataset. Commit timestamps (`2026-01-31`) represent a synthetic retrospective demonstration timeline.
