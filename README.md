# Image-Based Malnutrition Detection — Exploratory VAE Work

**B.Tech final-year team project | December 2024 – April 2025**

This repository documents an exploratory image-representation learning component from a final-year team project. The supplied notebook contains a convolutional variational autoencoder (VAE) implemented in PyTorch and a recorded 20-epoch training loop.

> **Scope:** The materials supplied for review do not demonstrate a completed, independently evaluated malnutrition classifier. This repository must not be described as a clinically validated malnutrition-detection system.

## My contribution

I contributed to model-training activities as part of the final-year project team. The repository documents the team's exploratory VAE work and does not claim sole authorship.

## What is included

- `notebooks/malnutrition_vae_exploration.ipynb` — cleaned, documented notebook for dataset inspection and exploratory VAE training.
- `requirements.txt` — core Python dependencies.
- `data/README.md` — dataset placement, provenance and privacy notes.
- `docs/methodology.md` — concise description of the implemented workflow and its limitations.

## Method overview

The notebook uses Torchvision to resize RGB images to 32 × 32 and convert them to tensors. A convolutional VAE encodes each image into a 20-dimensional latent representation and attempts to reconstruct the input. The loss combines binary-cross-entropy reconstruction loss and KL divergence. The training function uses Adam and defaults to 20 epochs.

The cleaned notebook uses `ToTensor()` inputs in `[0, 1]` to match the sigmoid decoder output and binary-cross-entropy reconstruction loss. The original notebook used a `[-1, 1]` normalisation with this loss; that mismatch has been corrected in the cleaned workflow. Therefore, a new run is required and its results must not be presented as the original notebook's outputs.

## Dataset status and evaluation warning

The supplied archive contained 60 training images and 60 test images. A SHA-256 audit found 60 exact image matches across the two folders: every training image also appeared in the test folder. Thus, the provided split is not an independent train/test split and cannot support a valid generalisation claim.

The folder labels in the archive are `Normal` and `Diseases`. The supplied materials did not document the original image source, clinical definition of the labels, consent status or redistribution licence. **For these reasons, the images are intentionally not included in this public repository.** Do not upload them unless you have verified that redistribution is permitted and that privacy/consent requirements are met.

The original notebook defines a classifier and prediction helper, but it does not execute classifier training. Its prediction cell creates new model instances and leaves checkpoint loading commented out. No valid classification metrics are therefore reported here.

## Running the notebook

1. Create a Python environment and install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

2. If you have documented permission to use the dataset, arrange it locally as:

   ```text
   data/
   ├── train/
   │   ├── Normal/
   │   └── Diseases/
   └── test/
       ├── Normal/
       └── Diseases/
   ```

3. Open `notebooks/malnutrition_vae_exploration.ipynb` in Jupyter or Google Colab and run the cells in order.

The notebook checks for the local data folders and audits exact duplicates across the splits. It trains only the VAE; it does not train or evaluate a classifier.

## Individual contribution and academic integrity

This was a team project. My stated contribution was assisting with model-training activities. The repository is presented as a team project and does not claim that I independently conceived or implemented every component.

## Licence

No software licence has been added. The original source code and any third-party dataset remain subject to their respective ownership and terms. Dataset images are not redistributed in this repository.
