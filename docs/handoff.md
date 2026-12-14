# SIPJOLT – Project Handoff and Known Issues

## 1. Project Overview

SIPJOLT is a predictive maintenance analytics project
developed for the CIS480 Capstone course.

The project evaluates machine learning models and
exploratory visualizations to identify patterns associated
with manufacturing equipment failures.

| Field | Status |
| --- | --- |
| Project | SIPJOLT |
| Recommended Model | Random Forest – Cleaned Dataset |
| Deployment Classification | Instructional Prototype Only |
| Production Deployment | Not Approved |
| Independent Reproduction | Completed – Team Reported |
| Final Release Verification | Pending |

## 2. Recommended Model

The cleaned Random Forest model is the recommended
candidate for continued academic evaluation.

| Metric | Result |
| --- | ---: |
| Recall | 78.79% |
| False-Positive Rate | 1.45% |
| Precision | 65.00% |
| Accuracy | 97.89% |

The model meets both provisional performance requirements:
minimum recall of 75% and maximum FPR of 2%.

## 3. Setup and Execution

### Environment Requirements

- Python
- Jupyter Notebook
- Scikit-learn 1.9.1
- Required Python libraries listed in requirements.txt

### Installation

From the repository root, execute:

    python -m pip install -r requirements.txt

### Notebook Execution

1. Download or clone the complete repository.
2. Launch Jupyter Notebook from the project root.
3. Navigate to notebooks/modeling/.
4. Open the desired modeling notebook.
5. Restart the kernel and clear existing outputs.
6. Execute all notebook cells in order.
7. Compare the resulting metrics against the acceptance record.

## 4. Supporting Documentation

| Resource | Purpose |
| --- | --- |
| [README](../README.md) | Project overview and execution instructions |
| [Requirements](../requirements.txt) | Python dependencies |
| [Data Card](data_card.md) | Dataset characteristics and limitations |
| [Model Card](model_card.md) | Recommended model configuration and performance |
| [Acceptance Record](acceptance_record.md) | Validation and reproducibility evidence |
| [Modeling Notebooks](../notebooks/modeling/) | Model development and evaluation |
| [Modeling Utilities](../src/modeling/model_utils.py) | Shared modeling functions |

## 5. Known Issues and Limitations

| Issue | Description | Status |
| --- | --- | --- |
| Synthetic data | Performance has not been validated using real manufacturing equipment. | Open |
| Class imbalance | Machine failures represent a small proportion of observations. | Open |
| Evaluation splits | Original and cleaned datasets use non-identical evaluation splits. | Open |
| Probability calibration | Predicted probabilities have not been independently calibrated. | Open |
| Operational costs | Financial impacts of missed failures and false alarms remain unknown. | Open |
| Generalizability | Performance across real equipment and operating environments is unknown. | Open |
| Input validation | The existing validator requires improvements to inspect every input row. | Open |
| Dependency sensitivity | Initial Random Forest reproduction differences were resolved after aligning scikit-learn versions. | Resolved in team testing |
| Boundary testing | Additional operating conditions require evaluation. | Open |
| Tableau verification | Final six worksheets delivered; implementation of all visual feedback remains unverified. | Partial |
| Release verification | Final testing evidence must be associated with the locked release. | Pending |

Successful notebook execution does not independently
establish model correctness or deployment safety.

Boundary-testing heatmaps represent model-generated
predictions rather than observed field failure frequencies.

## 6. Prioritized Future Work

| Priority | Improvement | Value | Feasibility | Risk |
| --- | --- | --- | --- | --- |
| 1 | Expand boundary testing | High | High | Low |
| 2 | Leakage-safe cross-validation and model tuning | High | Medium | Medium |
| 3 | Derived-feature and model-boundary comparisons | Medium | High | Low |

### Priority 1: Expand Boundary Testing

- Evaluate additional rotational speed and temperature conditions.
- Expand torque and tool wear testing.
- Improve input validation to inspect every row.
- Test invalid torque and tool wear values independently.

### Priority 2: Cross-Validation and Model Tuning

- Continue leakage-safe model evaluation.
- Perform comparable tuning across candidate models.
- Evaluate performance consistency across multiple splits.
- Investigate probability calibration.

Training-set threshold tuning has already been implemented
for Logistic Regression.

### Priority 3: Feature and Model Comparisons

- Investigate additional derived features.
- Compare model behavior under extreme operating conditions.
- Evaluate potential improvements in model interpretability.

## 7. Maintenance and Monitoring Recommendations

Any continued development should include:

- Monitoring data and model drift.
- Reviewing subgroup error rates.
- Evaluating probability calibration.
- Tracking missed failures and false alarms.
- Maintaining dependency and environment documentation.
- Repeating acceptance tests following model or data changes.
- Preserving version-controlled evidence of revisions.

These recommendations represent proposed future controls,
not implemented production monitoring capabilities.

## 8. Visualization Handoff

The final Tableau workbook contains six exploratory
visualizations:

- Air temperature versus process temperature – Type L
- Air temperature versus process temperature – Type M
- Air temperature versus process temperature – Type H
- Torque versus rotational speed – Type L
- Torque versus rotational speed – Type M
- Torque versus rotational speed – Type H

The visualizations support exploratory analysis but do
not independently establish causal relationships or
validated operational failure thresholds.

## 9. Deployment Restrictions

The project remains an instructional prototype.

The model must not be used for:

- Automated equipment shutdown.
- Safety-critical decisions without qualified human review.
- Replacing maintenance personnel.
- Production deployment without additional validation.
- Confirming that equipment is safe solely from a prediction.

## 10. Final Handoff Status

The project provides a documented foundation for continued
predictive maintenance research and academic evaluation.

The recommended Random Forest model satisfies the
provisional performance requirements. However, real-world
validation, additional testing, and operational risk
assessment remain necessary before production use.
