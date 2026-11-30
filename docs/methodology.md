# Methodology and audit notes

## Implemented workflow

1. Load image files through a folder-based dataset structure (`Normal` and `Diseases`).
2. Resize RGB images to 32 × 32 and convert them to tensors.
3. Encode images with a convolutional VAE into a 20-dimensional latent representation.
4. Sample latent vectors using the reparameterisation trick.
5. Reconstruct inputs through a convolutional decoder with sigmoid output.
6. Optimise a loss combining binary-cross-entropy reconstruction loss and KL divergence using Adam for 20 epochs.

## Audit findings from the supplied archive

- 60 training files: 30 `Normal`, 30 `Diseases`.
- 60 test files: 30 `Normal`, 30 `Diseases`.
- SHA-256 comparison: all 60 training files have exact counterparts in the test folder.
- The notebook's classifier training/evaluation functions were defined but not called. The prediction cell uses newly initialised model instances while checkpoint loading is commented out.
- The original image source, label definitions and redistribution permissions were not included in the supplied archive.

## Consequences

The supplied train/test directories cannot be used for independent classification evaluation. The provided work supports describing an exploratory VAE training exercise, not a validated malnutrition classifier.
