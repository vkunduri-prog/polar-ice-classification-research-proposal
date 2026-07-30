# Modeling Plan

## Stage 1: Baselines

Begin with:

- Majority-class baseline
- Seasonal climatology
- Logistic Regression
- Random Forest
- Gradient-boosted trees

These models establish whether complex deep learning is necessary.

## Stage 2: Spatial model

A CNN can process local SAR image patches and learn texture and spatial structure.

The model design should document:

- Patch size
- Input channels
- Normalization
- Augmentation
- Class weighting
- Loss function
- Optimizer
- Early stopping
- Model-selection rule

## Stage 3: Temporal model

A temporal model is justified only when repeat observations of the same locations are available.

Options include:

- Temporal convolution
- LSTM or GRU
- Transformer encoder
- CNN plus temporal aggregation

## Stage 4: Data fusion

Environmental variables may be:

- Concatenated with image embeddings
- Encoded through a separate multilayer perceptron
- Fused at an intermediate layer
- Used by a late-fusion ensemble

## Experiment tracking

Every run should record:

- Dataset version
- Geographic and temporal split
- Random seed
- Hyperparameters
- Code commit
- Input variables
- Training curves
- Metrics
- Model artifact
