# Fraud Model Drift Monitoring

## Project Overview

A monitoring framework for identifying distribution changes in a
credit-card fraud detection model.

The project reuses an existing LightGBM fraud detection model and
monitors its behaviour across chronological transaction batches.

The model is not retrained or modified by the monitoring pipeline.

## Architecture

```text
Reference Transactions
        |
        v
Existing LightGBM Model
        |
        v
Reference Predictions
        |
        |
Production Batch 1 / Batch 2
        |
        v
Same Feature Engineering
        |
        v
Existing LightGBM Model
        |
        v
Production Predictions
        |
        +-----------------------+
        |                       |
        v                       v
   Feature Drift          Prediction Drift
   PSI + KS               Score Distribution
        |                  Fraud Prediction Rate
        |                       |
        +-----------+-----------+
                    |
                    v
             Performance Checks
             Precision / Recall
             F1 / AP / ROC-AUC
                    |
                    v
              Alert Engine
                    |
                    v
        Normal / Warning / Critical
                    |
                    v
             Reports and Charts
```

## Monitoring Capabilities

### 1. Feature Drift
- Population Stability Index (PSI)
- Kolmogorov-Smirnov (KS) statistic
- Multiple-testing correction using Benjamini-Hochberg
- Per-feature warning and critical status

### 2. Prediction Drift
- Mean and median fraud probability
- Probability distribution percentiles
- Predicted fraud rate
- KS comparison against reference prediction scores

### 3. Model Performance
- Precision
- Recall
- F1 score
- Average Precision
- ROC-AUC
- Confusion matrix

### 4. Alert Engine

Combines feature drift, prediction drift and performance degradation.

Possible statuses:
- NORMAL
- WARNING
- CRITICAL

Drift alerts indicate distribution changes. They do not independently
prove that model performance has deteriorated.

## Model Information

- Algorithm: LightGBM
- Model type: LGBMClassifier
- Number of input features: 31
- Decision threshold: 0.9741792932289002
- Original preprocessing: Project 1 feature engineering implementation

The original model artifact is preserved without retraining.

## Dataset

Dataset: Credit Card Fraud Detection (ULB)

Kaggle:
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

The original dataset and transaction-level files are intentionally
excluded from this repository.

Download the dataset separately and place it under:

```text
data/reference/creditcard.csv
```

The monitoring notebook should create the chronological reference and
production batches before running the monitoring pipeline.

## Chronological Evaluation

| Dataset | Transactions | Fraud cases | Fraud rate |
|---|---:|---:|---:|
| Reference | 199,364 | 384 | 0.1926% |
| Production Batch 1 | 42,721 | 56 | 0.1311% |
| Production Batch 2 | 42,722 | 52 | 0.1217% |

## Initial Monitoring Results

| Monitoring result | Batch 1 | Batch 2 |
|---|---:|---:|
| Critical features | 4 | 5 |
| Warning features | 13 | 12 |
| Prediction KS | 0.2190 | 0.1940 |
| Performance status | Normal | Normal |
| Overall alert | Critical | Critical |

The performance results matched the original validation and test
benchmarks exactly.

These are retrospective results using the original chronological
validation and test periods. They do not represent a live production
deployment or independent future-period validation.

## Repository Structure

```text
fraud-model-drift-monitoring/
├── artifacts/
│   └── model/
│       └── fraud_model.joblib
├── src/
│   └── features.py
├── config/
│   └── monitoring_thresholds.json
├── reports/
│   ├── drift/
│   ├── performance/
│   ├── charts/
│   └── model_training_metrics.json
├── notebooks/
├── README.md
├── MODEL_CARD.md
├── requirements.txt
└── .gitignore
```

## Installation

```bash
git clone <your-repository-url>
cd fraud-model-drift-monitoring

pip install -r requirements.txt
```

## Running

The monitoring workflow was developed and executed in Google Colab.

Run the monitoring notebook after providing the dataset and generating
the chronological batches.

The saved model, preprocessing code, configuration, reports and charts
are included in this repository.

## Important Limitations

1. Feature drift does not necessarily imply model degradation.
2. Performance evaluation requires actual transaction labels.
3. The reference predictions are in-sample and are not an unbiased
   performance benchmark.
4. The production batches used here are retrospective validation/test
   periods, not newly collected live production data.
5. PSI and KS thresholds are configurable monitoring heuristics.
6. Production deployment requires independent future-period validation,
   monitoring of delayed labels and operational alert delivery.

## Technology Stack

- Python
- Pandas
- NumPy
- SciPy
- Scikit-learn
- LightGBM
- Matplotlib
- Joblib
- Google Colab
