# Proposed Data Sources

## Sentinel-1 SAR

Sentinel-1 provides C-band radar observations suitable for monitoring in cloud cover and polar darkness.

Potential inputs include:

- VV backscatter
- VH backscatter
- Polarization ratios
- Acquisition angle
- Orbit direction
- Observation date
- Repeat-pass change features

The selected product type and acquisition mode must remain consistent enough for valid comparison.

## NSIDC

The National Snow and Ice Data Center provides multiple ice and snow products that may support:

- Reference labels
- Ice concentration
- Ice extent
- Melt timing
- Regional masks
- Comparison with established products

The final project must document the specific product name, version, resolution, temporal frequency, and license.

## ERA5

ERA5 environmental variables may provide context for melt and surface conditions.

Candidate variables include:

- 2-meter air temperature
- Skin temperature
- Total precipitation
- Snowfall
- Surface solar radiation
- Surface thermal radiation
- Wind speed and direction
- Sea-level pressure
- Snow depth

## Alignment problem

The three sources may differ in:

- Spatial resolution
- Coordinate reference system
- Observation time
- Coverage
- Missingness
- Measurement meaning

All resampling and temporal matching rules must be documented because they can strongly influence results.
