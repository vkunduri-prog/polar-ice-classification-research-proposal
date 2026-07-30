# Risks and Limitations

## Proposal-stage project

No implementation or validated benchmark is currently documented.

## Target ambiguity

Sea-ice type, snowmelt, surface wetness, and long-term ice loss are different problems. The project must choose a precise target.

## Label quality

Reference products may have coarser resolution or different acquisition times than Sentinel-1 scenes.

## Spatial leakage

Randomly dividing pixels can produce inflated test scores because neighboring samples are nearly identical.

## Seasonal confounding

A model may learn the month or temperature pattern instead of meaningful radar signatures.

## Regional transfer

Models trained in one polar region may fail in another due to differences in ice type, geography, weather, and acquisition geometry.

## Scale mismatch

ERA5 is much coarser than high-resolution SAR imagery. Upsampling ERA5 does not create new local information.

## Computational requirements

SAR preprocessing and deep learning can require substantial storage, memory, and compute. Resource requirements must be estimated after the study region and time range are chosen.

## Scientific responsibility

Maps should include uncertainty and data-coverage information. Predictions should not be presented as direct measurements when they are model estimates.
