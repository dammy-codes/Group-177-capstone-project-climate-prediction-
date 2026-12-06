# Group 177 — Climate-Sensitive Mortality Classification

## Project overview

This project explores the supplied mortality-record dataset and builds a machine-learning prototype to classify the provided `is_climate_sensitive` label. It follows an end-to-end workflow: exploratory data analysis, preprocessing and feature engineering, model comparison, evaluation, and interpretation.

The target is an existing label on the records. This project does not predict future deaths, estimate mortality risk for the general population, or establish that climate caused a death.

## Repository contents

- `01_climate_eda.ipynb` — explores the training data, checks data quality, and presents visual summaries.
- `02_climate_preprocessing.ipynb` — parses dates, engineers features, and prepares aligned training and test inputs.
- `03_climate_modeling.ipynb` — compares a baseline, logistic regression, and random forest using a chronological validation split; reports metrics and interprets model patterns.
- `requirements.txt` — Python packages needed to run the notebooks.
- `data/` — location for the course CSV files when running the notebooks locally.

## Data setup and privacy

The notebooks expect these local paths:

```text
data/train.csv
data/test.csv
```

The test file has no target labels, so it can be used to generate probabilities but not to calculate test-set performance. The dataset contains fields such as death dates, ages, locations, and coordinates. Do not commit the CSV files or row-level predictions to a public repository unless public sharing has been approved. If the data is not included, place the authorized course files in the `data/` folder before running the notebooks.

## How to run

1. Download or clone this repository.
2. Install the packages listed in `requirements.txt` in a Python environment with Jupyter Notebook or JupyterLab.
3. Place the authorized `train.csv` and `test.csv` files in the `data/` folder.
4. Open the notebooks and run them in order: `01_climate_eda.ipynb`, `02_climate_preprocessing.ipynb`, then `03_climate_modeling.ipynb`.
5. The modeling notebook writes generated predictions and model files to a local `output/` folder. These generated artifacts are not intended for public upload.

## Validation summary

On the chronological validation set (records from 2019-07-05 through 2022-12-13), the random forest achieved ROC-AUC **0.606** and Log Loss **0.654**. Tuned logistic regression achieved ROC-AUC **0.595** and Log Loss **0.663**. The simple baseline achieved ROC-AUC **0.500** and Log Loss **0.726**. The random forest led these comparisons on ROC-AUC and Log Loss, but overall validation performance was modest.

These results describe one time-based holdout and may not generalize to other years or locations. Feature-importance results show model associations, not causal effects. Because the test data is unlabeled, its generated probabilities cannot be evaluated for correctness using this dataset alone.

