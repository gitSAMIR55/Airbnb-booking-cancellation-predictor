# Airbnb's Cancellation Predictor

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikit-learn&logoColor=white)
![Task](https://img.shields.io/badge/Task-Imbalanced%20Binary%20Classification-0284C7)

![Airbnb's Cancellation Predictor Overview](reports/linkedin/linkedin_project_showcase.jpg)

## Problem Statement

Airbnb hosts lose revenue when guests cancel bookings at the last minute. This project builds a binary classification pipeline that predicts whether a booking will be canceled **within 14 days of arrival** (`1` = last-minute cancellation, `0` = not canceled within 14 days).

Early risk predictions enable hosts to take proactive action—such as requiring higher deposits, maintaining guest waitlists, or adjusting cancellation terms on high-risk bookings.

---

## Key Results & Why Accuracy Alone Misleads

Because only **~8.35%** of bookings are last-minute cancellations, accuracy alone is deceptive: predicting `"no cancellation"` for every booking yields **91.65% accuracy** with zero practical value. Optimizing for **recall**, **precision**, **F1-score**, and **decision threshold tuning** is essential.

| Model | Threshold | Cancellation Recall | Notes |
|-------|-----------|---------------------|-------|
| Naive Baseline ("Always No Cancel") | — | 0.0% | 91.65% accuracy, catches no cancellations |
| Random Forest (200 trees, default weights) | 0.50 | 3.1% | Heavily biased toward majority class |
| Random Forest (200 trees, `class_weight='balanced'`) | 0.50 | **41.2%** | **13.3x recall gain** over default Random Forest |

> **Precision–Recall Trade-off:** Boosting recall from `3.1%` to `41.2%` with `class_weight='balanced'` increases false positives (lowering precision). To avoid hiding this trade-off, [`notebooks/cancel_predictor.ipynb`](notebooks/cancel_predictor.ipynb) logs **Precision**, **F1-score**, **ROC-AUC**, and full **confusion matrices** across thresholds from `0.10` to `0.80`, letting hosts tune the threshold to match the cost of each action (e.g., low-cost waitlist outreach vs. stricter deposit rules).

---

## Dataset

- **Source & Adaptation:** Based on the public **Hotel Booking Demand** dataset (119,390 records, 32 features; Antonio, Almeida, & Nunes / Kaggle), adapted here to model last-minute (`<= 14` days before arrival) cancellation risk for short-term rental / Airbnb hosts.
- **Target:** Last-minute cancellation within 14 days of arrival (~8.35% positive class)
- **Cleaning & Leakage Prevention:**
  - Removed exact duplicate rows
  - Imputed missing `children` values with `0`
  - Constructed/validated the 14-day cancellation target and dropped post-booking data-leakage columns (`reservation_status`, `reservation_status_date`, `is_canceled`, `days_before_arrival`)

> **Note:** Raw CSV files are excluded via `.gitignore`. Place your dataset at `data/cancel_predictor_dataset.csv` before running the notebook.

---

## Approach & Pipeline

1. **Business Understanding & EDA** (`notebooks/cancel_predictor.ipynb`):
   - Target class-imbalance bar plot
   - Histograms for key numerical features (`lead_time`, `adr`, stay nights, special requests, previous cancellations)
   - Target-grouped box plots and categorical cancellation-rate bar plots (`deposit_type`, `market_segment`, `customer_type`, `hotel`)
2. **Stratified Split & Leak-Free Preprocessing**:
   - Stratified `70/30` train-test split (`random_state=42`) preserving the ~8.35% positive rate
   - `ColumnTransformer` fit on training data only: median imputation for numeric columns; most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categorical columns
3. **Modeling**:
   - Baseline `RandomForestClassifier(n_estimators=200, random_state=42)`
   - Class-weighted `RandomForestClassifier(n_estimators=200, class_weight="balanced", random_state=42)`
4. **Evaluation & Threshold Tuning**:
   - Confusion matrices, precision, recall, F1-score, and ROC-AUC
   - Threshold sweep (`0.10` to `0.80`) and Precision-Recall curve to select host-aligned operating thresholds
   - Top 15 feature importances from the balanced Random Forest

---

## Interactive Visual Overview

Download and open [`reports/cancel_predictor_dashboard.html`](reports/cancel_predictor_dashboard.html) locally in any browser for a self-contained interactive threshold & confusion-matrix explorer calibrated to the project specification.

---

## Repository Structure

```text
Airbnb-booking-cancellation-predictor/
├── data/
│   ├── .gitkeep
│   └── cancel_predictor_dataset.csv   # Add locally (ignored by git)
├── notebooks/
│   └── cancel_predictor.ipynb         # End-to-end EDA, modeling & threshold tuning
├── reports/
│   ├── cancel_predictor_dashboard.html
│   └── linkedin/
│       ├── 01_cover.jpg
│       ├── 02_class_imbalance_and_recall.jpg
│       ├── 03_ml_pipeline.jpg
│       └── linkedin_project_showcase.jpg
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Setup & Usage

1. **Clone the repository:**

   ```bash
   git clone https://github.com/gitSAMIR55/Airbnb-booking-cancellation-predictor.git
   cd Airbnb-booking-cancellation-predictor
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Add the dataset:**

   Place `cancel_predictor_dataset.csv` inside the `data/` directory.

5. **Run the notebook:**

   ```bash
   jupyter notebook notebooks/cancel_predictor.ipynb
   ```

---

## Author

- **Samir Mishra** ([@gitSAMIR55](https://github.com/gitSAMIR55))# Airbnb's Cancellation Predictor

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Random%20Forest-F7931E?logo=scikit-learn&logoColor=white)
![Task](https://img.shields.io/badge/Task-Imbalanced%20Binary%20Classification-0284C7)

![Airbnb's Cancellation Predictor Overview](reports/linkedin/linkedin_project_showcase.jpg)

## Problem Statement

Airbnb hosts lose revenue when guests cancel bookings at the last minute. This project builds a binary classification pipeline that predicts whether a booking will be canceled **within 14 days of arrival** (`1` = last-minute cancellation, `0` = not canceled within 14 days).

Early risk predictions enable hosts to take proactive action—such as requiring higher deposits, maintaining guest waitlists, or adjusting cancellation terms on high-risk bookings.

---

## Key Results & Why Accuracy Alone Misleads

Because only **~8.35%** of bookings are last-minute cancellations, accuracy alone is deceptive: predicting `"no cancellation"` for every booking yields **91.65% accuracy** with zero practical value. Optimizing for **recall**, **precision**, **F1-score**, and **decision threshold tuning** is essential.

| Model | Threshold | Cancellation Recall | Notes |
|-------|-----------|---------------------|-------|
| Naive Baseline ("Always No Cancel") | — | 0.0% | 91.65% accuracy, catches no cancellations |
| Random Forest (200 trees, default weights) | 0.50 | 3.1% | Heavily biased toward majority class |
| Random Forest (200 trees, `class_weight='balanced'`) | 0.50 | **41.2%** | **13.3x recall gain** over default Random Forest |

> **Precision–Recall Trade-off:** Boosting recall from `3.1%` to `41.2%` with `class_weight='balanced'` increases false positives (lowering precision). To avoid hiding this trade-off, [`notebooks/cancel_predictor.ipynb`](notebooks/cancel_predictor.ipynb) logs **Precision**, **F1-score**, **ROC-AUC**, and full **confusion matrices** across thresholds from `0.10` to `0.80`, letting hosts tune the threshold to match the cost of each action (e.g., low-cost waitlist outreach vs. stricter deposit rules).

---

## Dataset

- **Source & Adaptation:** Based on the public **Hotel Booking Demand** dataset (119,390 records, 32 features; Antonio, Almeida, & Nunes / Kaggle), adapted here to model last-minute (`<= 14` days before arrival) cancellation risk for short-term rental / Airbnb hosts.
- **Target:** Last-minute cancellation within 14 days of arrival (~8.35% positive class)
- **Cleaning & Leakage Prevention:**
  - Removed exact duplicate rows
  - Imputed missing `children` values with `0`
  - Constructed/validated the 14-day cancellation target and dropped post-booking data-leakage columns (`reservation_status`, `reservation_status_date`, `is_canceled`, `days_before_arrival`)

> **Note:** Raw CSV files are excluded via `.gitignore`. Place your dataset at `data/cancel_predictor_dataset.csv` before running the notebook.

---

## Approach & Pipeline

1. **Business Understanding & EDA** (`notebooks/cancel_predictor.ipynb`):
   - Target class-imbalance bar plot
   - Histograms for key numerical features (`lead_time`, `adr`, stay nights, special requests, previous cancellations)
   - Target-grouped box plots and categorical cancellation-rate bar plots (`deposit_type`, `market_segment`, `customer_type`, `hotel`)
2. **Stratified Split & Leak-Free Preprocessing**:
   - Stratified `70/30` train-test split (`random_state=42`) preserving the ~8.35% positive rate
   - `ColumnTransformer` fit on training data only: median imputation for numeric columns; most-frequent imputation + `OneHotEncoder(handle_unknown="ignore")` for categorical columns
3. **Modeling**:
   - Baseline `RandomForestClassifier(n_estimators=200, random_state=42)`
   - Class-weighted `RandomForestClassifier(n_estimators=200, class_weight="balanced", random_state=42)`
4. **Evaluation & Threshold Tuning**:
   - Confusion matrices, precision, recall, F1-score, and ROC-AUC
   - Threshold sweep (`0.10` to `0.80`) and Precision-Recall curve to select host-aligned operating thresholds
   - Top 15 feature importances from the balanced Random Forest

---

## Interactive Visual Overview

Download and open [`reports/cancel_predictor_dashboard.html`](reports/cancel_predictor_dashboard.html) locally in any browser for a self-contained interactive threshold & confusion-matrix explorer calibrated to the project specification.

---

## Repository Structure

```text
Airbnb-booking-cancellation-predictor/
├── data/
│   ├── .gitkeep
│   └── cancel_predictor_dataset.csv   # Add locally (ignored by git)
├── notebooks/
│   └── cancel_predictor.ipynb         # End-to-end EDA, modeling & threshold tuning
├── reports/
│   ├── cancel_predictor_dashboard.html
│   └── linkedin/
│       ├── 01_cover.jpg
│       ├── 02_class_imbalance_and_recall.jpg
│       ├── 03_ml_pipeline.jpg
│       └── linkedin_project_showcase.jpg
├── .gitignore
├── README.md
└── requirements.txt
```

---

## Setup & Usage

1. **Clone the repository:**

   ```bash
   git clone https://github.com/gitSAMIR55/Airbnb-booking-cancellation-predictor.git
   cd Airbnb-booking-cancellation-predictor
   ```

2. **Create and activate a virtual environment:**

   ```bash
   python -m venv .venv
   # Windows PowerShell:
   .venv\Scripts\Activate.ps1
   # macOS / Linux:
   source .venv/bin/activate
   ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Add the dataset:**

   Place `cancel_predictor_dataset.csv` inside the `data/` directory.

5. **Run the notebook:**

   ```bash
   jupyter notebook notebooks/cancel_predictor.ipynb
   ```

---

## Author

- **Samir Mishra** ([@gitSAMIR55](https://github.com/gitSAMIR55))
