# Airbnb's Cancellation Predictor

## Problem Statement

Airbnb hosts lose revenue when guests cancel bookings at the last minute.
This project builds a binary classification model that predicts whether a
booking will be canceled within 14 days of arrival (`1` = canceled, `0` = not
canceled). Hosts can use these predictions to act early, for example by
requiring higher deposits, maintaining waitlists, or adjusting cancellation
charges.

## Dataset

- 119,390 booking records with 32 features
- Target: last-minute cancellation (about 8.35% of records, so the data is imbalanced)
- Cleaning: removed exact duplicates, filled missing `children` values with `0`, dropped data-leakage columns

Place the dataset file at `data/cancel_predictor_dataset.csv` before running the notebook.

## Approach

1. Business understanding and EDA (histograms, box plots, bar plots)
2. Stratified 70/30 train-test split with `random_state=42`
3. Random Forest Classifier (200 estimators) with `class_weight='balanced'`
4. Evaluation using confusion matrix, precision, recall, and F1, with threshold tuning

## Results

| Model | Recall (cancellations) |
|-------|------------------------|
| Random Forest, default threshold 0.5 | 3.1% |
| Random Forest with `class_weight='balanced'` | 41.2% |

Accuracy alone is misleading here: predicting "no cancellation" for every booking gives 91.65% accuracy with no practical value.

## Project Structure

```text
cancel-predictor/
├── data/
│   └── cancel_predictor_dataset.csv
├── notebooks/
│   └── cancel_predictor.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## Setup & Usage

1. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Add your dataset to `data/cancel_predictor_dataset.csv`.

4. Launch Jupyter and open `notebooks/cancel_predictor.ipynb`:

   ```bash
   jupyter notebook notebooks/cancel_predictor.ipynb
   ```
