# Land-Cover Classification from Sentinel-2 Imagery

CAHSI LREU research project on automated land-cover classification using multispectral satellite imagery.

## Overview
A convolutional neural network (CNN) trained on the 13-band EuroSAT dataset (Sentinel-2) to classify 64x64 image patches into 10 land-cover classes.

## Results (baseline CNN)
| Input | Test accuracy (5,400 images) | Training accuracy |
|---|---|---|
| 13 bands, run 1 | 96.0% | 99.7% |
| 13 bands, run 2 | 96.3% | 99.7% |
| RGB only (bands 4, 3, 2), one run | 90.6% | 98.2% |

- With this CNN, RGB-only input scored about 5 to 6 points lower than all 13 bands, and overfit more.
- These are preliminary results: few runs, no fixed random seeds, and accuracy taken at the last epoch (30). RGB validation accuracy varied between 84.6% and 90.1% over the last three epochs.
- 2.0M parameters, about 3 to 4 minutes of training per run on a Colab T4 GPU

## Notebooks
- `notebooks/02_eurosat_baseline.ipynb`: EuroSAT download, loading, preprocessing, and CNN training (13 bands)
- `notebooks/03_eurosat_rgb.ipynb`: the same CNN trained on RGB only (bands 4, 3, 2), with a validation split and one final test check

## Setup
Runs on Google Colab with a GPU (connected through the Colab extension for VS Code). EuroSAT is downloaded from Hugging Face (`torchgeo/eurosat`) into Google Drive (notebook 02) or the gitignored `data/` folder (notebook 03); the data is not stored in this repository.

## Next steps
- Batch normalization, data augmentation, and early stopping
- Repeat the 13-band vs. RGB-only comparison with several random seeds, and compare accuracy per class
- Transfer learning (pretrained ResNet)
