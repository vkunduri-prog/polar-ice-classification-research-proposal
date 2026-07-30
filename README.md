# Polar Ice Classification and Snowmelt Analysis — Research Proposal

A documentation-first scientific machine learning proposal for combining **Sentinel-1 Synthetic Aperture Radar (SAR)** imagery with **NSIDC** reference data and **ERA5** environmental variables to study sea-ice classes and snowmelt conditions.

> **Project status:** This repository documents a research proposal and system design. It is not presented as a completed trained model, deployed system, or validated 90%-accuracy result.

## Research objective

Polar ice monitoring is challenging because optical satellite imagery can be limited by clouds, darkness, and seasonal conditions. Sentinel-1 SAR can provide all-weather, day-and-night observations, while environmental reanalysis variables can help explain changes in surface and melt conditions.

The proposed workflow investigates whether fused satellite and environmental data can support:

- Sea-ice or surface-condition classification
- Snowmelt-state analysis
- Temporal change detection
- Uncertainty-aware scientific interpretation

## Proposed data sources

| Source | Proposed role |
|---|---|
| Sentinel-1 SAR | Radar backscatter and polarization information |
| NSIDC datasets | Ice-related reference products, labels, and validation context |
| ERA5 | Temperature, precipitation, wind, radiation, and other environmental variables |

Exact products, regions, resolutions, and time ranges must be finalized before implementation.

## Proposed pipeline

```mermaid
flowchart LR
    A[Sentinel-1 SAR] --> D[Spatial and temporal alignment]
    B[NSIDC reference data] --> D
    C[ERA5 variables] --> D

    D --> E[Quality control]
    E --> F[SAR preprocessing]
    E --> G[Environmental feature preparation]

    F --> H[Feature extraction]
    G --> H

    H --> I[Train / validation / test split]
    I --> J[Baseline models]
    I --> K[Spatial model]
    I --> L[Temporal or spatiotemporal model]

    J --> M[Evaluation]
    K --> M
    L --> M

    M --> N[Uncertainty analysis]
    N --> O[Maps, trends, and scientific interpretation]
```

## Proposed technical work

### Data acquisition

- Select a study region and seasonal window.
- Download Sentinel-1 scenes with consistent acquisition geometry.
- Select NSIDC reference products appropriate to the target.
- Extract ERA5 variables over corresponding locations and dates.

### SAR preprocessing

Potential steps include:

- Orbit-file application
- Thermal-noise removal
- Radiometric calibration
- Speckle filtering
- Terrain correction
- Reprojection
- Spatial resampling
- Polarization-channel preparation

The exact sequence depends on the selected Sentinel-1 product level and research target.

### Feature engineering

Candidate features include:

- VV and VH backscatter
- VV/VH ratio
- Local texture measures
- Temporal backscatter change
- Temperature
- Precipitation or snowfall
- Wind variables
- Surface radiation
- Freeze–thaw indicators
- Seasonal and geographic variables

### Modeling

A staged evaluation should begin with interpretable baselines before deep learning:

1. Logistic Regression
2. Random Forest or gradient-boosted trees
3. CNN-based spatial classifier
4. Temporal model if repeat observations are available
5. Spatiotemporal fusion model only after baseline validation

## Evaluation strategy

Recommended evaluation dimensions include:

- Balanced accuracy
- Macro F1
- Per-class precision and recall
- Confusion matrix
- Calibration
- Spatial holdout performance
- Temporal holdout performance
- Performance across seasons and regions
- Uncertainty and out-of-distribution detection

Random pixel-level splits should be avoided because neighboring pixels can leak nearly identical information into training and test sets.

## Scientific risks

- Reference labels may be coarse or temporally misaligned.
- SAR backscatter varies with incidence angle and surface conditions.
- Speckle and preprocessing choices can dominate model behavior.
- Environmental correlations do not establish physical causation.
- Models may fail when transferred across regions or seasons.
- Melt-state and ice-type targets must be precisely defined.

## Repository structure

```text
polar-ice-classification-research-proposal/
├── README.md
├── CODE_AVAILABILITY.md
├── RESEARCH_STATUS.md
├── requirements.txt
├── .gitignore
└── docs/
    ├── RESEARCH_QUESTIONS.md
    ├── DATA_SOURCES.md
    ├── PROPOSED_ARCHITECTURE.md
    ├── PREPROCESSING.md
    ├── FEATURE_ENGINEERING.md
    ├── MODELING_PLAN.md
    ├── EVALUATION_AND_UNCERTAINTY.md
    ├── RISKS_AND_LIMITATIONS.md
    └── PROJECT_EXPLANATION.md
```

## Documentation

- [Research questions](docs/RESEARCH_QUESTIONS.md)
- [Data sources](docs/DATA_SOURCES.md)
- [Proposed architecture](docs/PROPOSED_ARCHITECTURE.md)
- [Preprocessing](docs/PREPROCESSING.md)
- [Feature engineering](docs/FEATURE_ENGINEERING.md)
- [Modeling plan](docs/MODELING_PLAN.md)
- [Evaluation and uncertainty](docs/EVALUATION_AND_UNCERTAINTY.md)
- [Risks and limitations](docs/RISKS_AND_LIMITATIONS.md)
- [Project explanation](docs/PROJECT_EXPLANATION.md)
