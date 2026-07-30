# Evaluation and Uncertainty

## Leakage-resistant splits

Avoid random pixel-level splits. Nearby pixels from the same scene are highly correlated.

Use at least one of:

- Scene-level split
- Spatial-region holdout
- Seasonal holdout
- Year-based holdout
- Combined spatial-temporal holdout

## Classification metrics

Recommended metrics:

- Balanced accuracy
- Macro F1
- Per-class precision and recall
- Confusion matrix
- Matthews correlation coefficient
- Area under the precision-recall curve where appropriate

## Calibration

A model used for scientific monitoring should communicate confidence.

Evaluate:

- Reliability diagrams
- Expected calibration error
- Brier score
- Confidence thresholds
- Coverage versus accuracy

## Uncertainty sources

Uncertainty may arise from:

- Label error
- Temporal mismatch
- Spatial resampling
- SAR speckle
- Sensor geometry
- Environmental interpolation
- Model uncertainty
- Domain shift

## Uncertainty outputs

Results should include:

- Prediction-probability maps
- Low-confidence masks
- Out-of-distribution flags
- Regional error summaries
- Sensitivity to preprocessing choices
- Confidence intervals across repeated runs

## Scientific interpretation

A high classification score does not prove a physical mechanism. Model findings should be compared with established cryosphere knowledge and reviewed for plausible causal interpretation.
