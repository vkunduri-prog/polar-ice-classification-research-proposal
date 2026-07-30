# Proposed Feature Engineering

## SAR features

Candidate features include:

- VV backscatter
- VH backscatter
- VV/VH ratio
- VV minus VH
- Local mean and standard deviation
- Gray-level co-occurrence texture features
- Edge or gradient measures
- Multi-date backscatter change
- Incidence angle
- Orbit direction

## Environmental features

Candidate ERA5 features include:

- Air temperature
- Skin temperature
- Recent temperature accumulation
- Freeze–thaw cycles
- Precipitation
- Snowfall
- Radiation
- Wind
- Pressure

## Temporal features

- Day of year
- Month
- Days since seasonal melt onset
- Lagged environmental variables
- Rolling environmental summaries
- Previous SAR observation difference

## Spatial context

- Latitude and longitude
- Distance to coast
- Region identifier
- Static land/ocean mask
- Ice climatology

Spatial features can improve accuracy while also encouraging geographic memorization. Performance should therefore be tested on held-out regions.

## Feature ablation

The experimental plan should compare:

1. SAR only
2. ERA5 only
3. SAR plus ERA5
4. SAR plus temporal features
5. Full fused feature set

This identifies whether each data source adds measurable value.
