# Tourism Experience Analytics

An end-to-end analytics and machine-learning project for exploring tourism experiences, predicting visitor ratings and travel modes, and recommending attractions. The project includes a Streamlit app, a data pipeline, trained model artifacts, analysis notebooks, and evaluation reports.

![Python](https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/App-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Models](https://img.shields.io/badge/Models-XGBoost%20%7C%20LightGBM-2E8B57)

## Explore the app

Launch the app to use its four modules:

1. **Rating Predictor** — estimates a visitor's rating for an attraction.
2. **Visit Mode Classifier** — predicts Business, Couples, Family, Friends, or Solo.
3. **Attraction Recommender** — offers hybrid, content-based, and collaborative recommendations for existing or new visitors, plus similar-attraction suggestions.
4. **Analytics Dashboard** — explores tourism KPIs, visit patterns, geography, attractions, and model metrics.

## Quick start

The repository includes a processed dataset and trained model artifacts, so you can start the app without rerunning training.

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
streamlit run app.py
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit, usually <http://localhost:8501>. Stop the server with `Ctrl+C`.

For notebook and test tools, install the optional development dependencies:

```bash
python -m pip install -r requirements-dev.txt
```

## Data and workflow

The pipeline combines nine Excel tables in `data/raw/` (transactions, users, attractions, and geographic and classification lookups) into the master dataset in `data/processed/`. The current processed dataset contains **52,930 rows and 30 columns**.

To rebuild the dataset, retrain both prediction models, and evaluate the recommender:

```bash
python -m src.run_all
```

To regenerate the exploratory analysis figures as well:

```bash
python -m src.run_all --with-eda
```

Individual pipeline steps are also available:

```bash
python -m src.data_pipeline
python -m src.train_regression
python -m src.train_classification
python -m src.recommender
python -m src.eda
```

The source tables have an attraction-city ID collision that is corrected in the data pipeline: local attraction city codes `1`, `2`, and `3` are remapped to Bali, Malang, and Yogyakarta. See [`reports/DATA_DICTIONARY.md`](reports/DATA_DICTIONARY.md) for the schema and data-quality details.

## Models and evaluation

The project uses native XGBoost and LightGBM APIs with custom NumPy/Pandas/SciPy preprocessing and metrics. It does not depend on scikit-learn.

| Task | Selected approach | Holdout results |
|---|---|---|
| Rating prediction | XGBoost regression | RMSE `0.9060`, MAE `0.7085`, R² `0.1289` |
| Visit-mode prediction | LightGBM classification | Accuracy `0.5211`, Macro F1 `0.3832`, Weighted F1 `0.4897` |
| Recommendation | Hybrid content + item-item collaborative filtering | Precision@10 `0.066`, Recall@10 `0.660`, MAP@10 `0.2567` |

These are evaluation results, not guarantees of individual predictions. Rating performance is modest, and visit-mode classes are imbalanced. The [project report](reports/PROJECT_REPORT.md) includes baselines, cross-validation results, and evaluation details; the [model card](reports/MODEL_CARD.md) documents intended use and limitations.

To run a separate holdout accuracy check:

```bash
python scripts/evaluate_models.py
```

This writes `reports/accuracy_check.json`.

## Command-line predictions

The saved models can also be used from the command line:

```bash
python -m src.predict rating --user-continent Europe --user-region "Western Europe" --user-country "United Kingdom" --user-city London --attraction-id 640 --visit-mode Couples --year 2018 --month 7

python -m src.predict visit-mode --user-continent Europe --user-region "Western Europe" --user-country "United Kingdom" --user-city London --attraction-id 640 --year 2018 --month 7
```

## Tests and notebooks

Run the smoke tests:

```bash
python scripts/smoke_test.py
python -m pytest -q
```

To include the headless Streamlit app checks:

```bash
python scripts/smoke_test.py --with-app
```

The notebooks contain the data audit, exploratory analysis, modeling results, and recommendation analysis. Execute them with:

```bash
python scripts/execute_notebook.py 01_Data_Understanding.ipynb notebooks/eda_analysis.ipynb notebooks/modeling_results.ipynb notebooks/recommendation_analysis.ipynb
```

## Run with Docker

```bash
docker build -t tourism-analytics .
docker run --rm -p 8501:8501 tourism-analytics
```

Then open <http://localhost:8501>.

## Project layout

```text
app.py                         Streamlit application
src/                           Data pipeline, features, models, recommender, CLI
data/raw/                      Source Excel tables
data/processed/                Processed master dataset
models/                        Trained models, preprocessors, metadata
notebooks/                     EDA, modeling, and recommendation notebooks
reports/                       Metrics, figures, project report, and model card
scripts/                       Smoke test, notebook runner, holdout evaluation
tests/                         Test suite
requirements.txt               Runtime dependencies
requirements-dev.txt           Optional notebook and test dependencies
requirements-lock.txt          Exact runtime package versions
Dockerfile                     Container image for the Streamlit app
```

## Further documentation

- [Project report](reports/PROJECT_REPORT.md)
- [Data dictionary](reports/DATA_DICTIONARY.md)
- [Model card](reports/MODEL_CARD.md)
- [App guide](reports/APP_GUIDE.md)

## License and data

No license file is currently included. The repository's code and data therefore do not have an explicit reuse license; check the rights and terms for the source dataset before redistributing or reusing it.
