# Proposed Preprocessing

## Sentinel-1

The final workflow may require:

1. Scene selection
2. Orbit correction
3. Thermal-noise removal
4. Radiometric calibration
5. Speckle filtering
6. Terrain correction
7. Reprojection
8. Incidence-angle handling
9. Cropping to the study area
10. Common-grid resampling

The exact sequence must match the selected product and processing software.

## NSIDC reference data

Reference products should be:

- Quality filtered
- Reprojected
- Resampled carefully
- Matched to the SAR observation time
- Converted into explicit labels or continuous targets
- Masked where reference confidence is insufficient

## ERA5 variables

ERA5 variables should be:

- Selected using physical reasoning
- Aggregated over a justified time window
- Spatially interpolated to the modeling grid
- Checked for temporal leakage

For example, a model predicting melt on a given date should not use environmental observations from after that date.

## Missing data

Missing values should not be filled automatically without considering why they are missing.

Possible strategies include:

- Masking invalid regions
- Model-based imputation for environmental variables
- Missingness indicators
- Excluding low-coverage samples
- Reporting coverage separately from model performance

## Normalization

Normalization statistics must be calculated from the training partition only and then applied unchanged to validation and test data.
