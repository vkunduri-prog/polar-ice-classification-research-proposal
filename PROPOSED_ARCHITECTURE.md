# Proposed Architecture

## Data layer

```mermaid
flowchart TD
    A[Sentinel-1 catalog] --> D[Acquisition manifest]
    B[NSIDC catalog] --> D
    C[ERA5 catalog] --> D
    D --> E[Versioned raw storage]
    E --> F[Metadata and provenance table]
```

Every artifact should retain:

- Source product
- Version
- Acquisition date
- Spatial footprint
- Processing history
- Quality flags
- License or use restrictions

## Processing layer

```mermaid
flowchart TD
    A[SAR scenes] --> B[SAR preprocessing]
    C[NSIDC product] --> D[Label preparation]
    E[ERA5 data] --> F[Environmental preparation]

    B --> G[Common grid]
    D --> G
    F --> G

    G --> H[Feature dataset]
    H --> I[Versioned train/validation/test partitions]
```

## Modeling layer

The pipeline should compare:

- Seasonal or majority-class baseline
- Linear model
- Tree-based model
- CNN spatial model
- Optional temporal or spatiotemporal model

## Reporting layer

Outputs should include:

- Class maps
- Error maps
- Confusion matrices
- Reliability diagrams
- Uncertainty maps
- Regional and seasonal performance
- Data-coverage maps
- Model-card documentation
