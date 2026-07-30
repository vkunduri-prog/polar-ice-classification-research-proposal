# Research Questions

## Primary question

Can Sentinel-1 SAR observations combined with environmental variables improve classification of polar surface or sea-ice conditions compared with single-source baselines?

## Supporting questions

1. Which radar features are most informative for the selected target classes?
2. Do ERA5 variables improve classification beyond SAR-only features?
3. How robust is the model across seasons, locations, and acquisition conditions?
4. Can the workflow distinguish true environmental change from sensor or preprocessing variation?
5. How should model uncertainty be communicated in scientific maps and trends?

## Target-definition requirement

Before implementation, the project must select one clearly defined prediction target, for example:

- Sea-ice type
- Melt versus non-melt state
- Snow wetness class
- Surface-condition class
- Change/no-change event
- Future melt indicator

Combining several targets without separate labels and evaluation plans would make the results difficult to interpret.

## Hypothesis examples

### Data-fusion hypothesis

A model using SAR and ERA5 features will outperform a comparable SAR-only model on spatially and temporally held-out data.

### Generalization hypothesis

Performance will decrease on unseen regions or seasons, revealing the importance of domain shift and uncertainty estimation.
