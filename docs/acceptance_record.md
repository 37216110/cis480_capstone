# SIPJOLT – Final Acceptance and Validation Record

## 1. Acceptance Criteria

The following provisional performance requirements were
established for evaluating the predictive maintenance models:

- Minimum recall: 75%
- Maximum false-positive rate (FPR): 2%
- Reproducible model evaluation
- Consistent data preprocessing
- Documented model limitations
- Appropriate restrictions on operational use

These criteria support academic evaluation and do not
establish production readiness.

## 2. Data and Historical Validation

| Validation Test | Expected Result | Actual Result | Status | Evidence |
| --- | --- | --- | --- | --- |
| Raw data quality | 10,000 records; no missing values or duplicates | 10,000 records, 14 columns; zero missing values or duplicates | Pass | data_audit.txt |
| Consistency filter | 9,973 retained records; 330 failures | 27 inconsistent records removed; expected counts matched | Pass | data_audit.txt |
| T06 baseline reproduction | TN: 1,929; FN: 66 | Expected counts matched | Pass | t06_run.txt |
| T06 balanced Logistic Regression reproduction | TP: 57; FP: 362 | Expected counts matched; FPR: 18.77% | Reproduction pass; performance fail | t06_run.txt |
| Machine type failure calculations | Failure counts divided by machine type totals | L: 231/5,984; M: 79/2,991; H: 20/998 | Pass | data_audit.txt |

The historical data calculations and T06 execution were
completed on December 6, 2026.

## 3. Final Model Performance Validation

| Model | Recall | FPR | Recall Gate | FPR Gate | Overall |
| --- | ---: | ---: | --- | --- | --- |
| Random Forest – Original | 77.94% | 1.92% | Pass | Pass | Pass |
| Random Forest – Cleaned | 78.79% | 1.45% | Pass | Pass | Pass |
| Tuned Logistic Regression – Original | 41.18% | 1.76% | Fail | Pass | Fail |
| Tuned Logistic Regression – Cleaned | 51.52% | 1.97% | Fail | Pass | Fail |

The cleaned Random Forest model remains the recommended
candidate because it achieved the highest recall while
remaining below the maximum allowable false-positive rate.

## 4. Recommended Model Validation

### Random Forest – Cleaned Dataset

| Metric | Expected | Actual | Status |
| --- | --- | --- | --- |
| Recall | At least 75% | 78.79% | Pass |
| False-positive rate | No greater than 2% | 1.45% | Pass |
| Precision | Reported | 65.00% | Documented |
| Accuracy | Reported | 97.89% | Documented |
| Evaluation records | 1,995 | 1,995 | Pass |

### Confusion Matrix Results

| Classification | Count |
| --- | ---: |
| True positives | 52 |
| False negatives | 14 |
| False positives | 28 |
| True negatives | 1,901 |
| Total | 1,995 |

## 5. Logistic Regression Threshold Validation

| Dataset | Classification Threshold | Recall | FPR |
| --- | ---: | ---: | ---: |
| Original | 0.2320 | 41.18% | 1.76% |
| Cleaned | 0.2210 | 51.52% | 1.97% |

Threshold tuning improved recall relative to the respective
default Logistic Regression results while maintaining an
FPR below 2%.

Neither tuned Logistic Regression model satisfied the
minimum recall requirement.

## 6. Independent Reproducibility Testing

| Field | Description |
| --- | --- |
| Model developer | Brett Harrison |
| Independent tester | Wynn Nguyen |
| Scope | All four modeling notebooks |
| Initial issue | Random Forest results differed between environments |
| Investigation | Compared notebook execution results and software dependencies |
| Resolution | Aligned the scikit-learn version to 1.9.1 |
| Final outcome | All four model results matched, as reported by the team |
| Reproduction status | Pass – team-reported |
| Frozen release verification | Pending final release |

The initial discrepancy demonstrated the importance of
consistent software dependencies. The project dependency
requirements were updated to specify scikit-learn 1.9.1.

## 7. Supporting Evidence

### Modeling Notebooks

- [Random Forest – Original](../notebooks/modeling/random_forest.ipynb)
- [Random Forest – Cleaned](../notebooks/modeling/random_forest_no_inconsistent.ipynb)
- [Logistic Regression – Original](../notebooks/modeling/logistic_regression.ipynb)
- [Logistic Regression – Cleaned](../notebooks/modeling/logistic_regression_no_inconsistent.ipynb)

### Supporting Documentation

- [Project README](../README.md)
- [Dependency Requirements](../requirements.txt)
- [Data Card](data_card.md)
- [Model Card](model_card.md)
- [Shared Modeling Utilities](../src/modeling/model_utils.py)

## 8. Remaining Limitations

- The models were evaluated using synthetic manufacturing data.
- Real-world equipment performance has not been validated.
- The original and cleaned datasets use different evaluation
  splits and do not establish a causal effect from data cleaning.
- Software dependency differences may affect reproducibility.
- Additional calibration and boundary testing are recommended.
- The recommended model still produces missed failures and
  false alarms.
- Final verification against the locked release remains required.

## 9. Final Acceptance Decision

| Evaluation Area | Status |
| --- | --- |
| Data quality validation | Pass |
| Historical baseline reproduction | Pass |
| Random Forest performance requirements | Pass |
| Logistic Regression performance requirements | Fail |
| Independent model reproduction | Pass – team-reported |
| Frozen release verification | Pending |
| Production readiness | Not approved |

**Recommended Model:** Random Forest – Cleaned Dataset

**Deployment Classification:** Instructional Prototype Only

The recommended model satisfies the provisional performance
requirements for academic evaluation. Additional validation
is required before operational or production use.
