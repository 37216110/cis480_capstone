# SIPJOLT – Model Card

## Model Overview

| Field | Description |
| --- | --- |
| Model | Random Forest Classifier |
| Purpose | Flag observations for hypothetical human inspection |
| Dataset | Cleaned AI4I 2020 Predictive Maintenance Dataset |
| Training Records | 7,978 |
| Evaluation Records | 1,995 |
| Deployment Status | Instructional prototype only |

## Model Performance

| Metric | Result |
| --- | ---: |
| Recall | 78.79% |
| False-Positive Rate | 1.45% |
| Precision | 65.00% |
| Accuracy | 97.89% |

## Confusion Matrix

| Classification | Count |
| --- | ---: |
| True Positives (TP) | 52 |
| False Negatives (FN) | 14 |
| False Positives (FP) | 28 |
| True Negatives (TN) | 1,901 |

## Model Configuration

| Parameter | Value |
| --- | --- |
| Number of Trees | 300 |
| Minimum Samples per Leaf | 2 |
| Class Weights | Balanced |
| Classification Threshold | 0.50 |
| Random Seed | 42 |
| Scikit-learn Version | 1.9.1 |

## Baseline Comparison

- No-failure baseline: 0% recall.
- Tuned Logistic Regression: Below the minimum recall requirement.
- Random Forest: Meets both provisional performance requirements.

## Intended and Prohibited Uses

- Academic research and evaluation only.
- No automated equipment shutdown.
- No production deployment.
- Human review required for any future operational application.

## Proposed Monitoring

- Data and model drift.
- Subgroup error rates.
- Probability calibration.
- Human review of predictions.

## Reproducibility

The model results were independently reproduced by a team
member after resolving a scikit-learn version discrepancy.

## Deployment Readiness

**Status: Instructional Prototype Only**

Additional real-world validation is required before
operational deployment.
