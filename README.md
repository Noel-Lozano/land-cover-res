# Land-Cover Classification from Sentinel-2 Imagery

CAHSI LREU research project on automated land-cover classification using multispectral satellite imagery.

## Overview
A convolutional neural network (CNN) trained on the 13-band EuroSAT dataset (Sentinel-2) to classify 64x64 image patches into 10 land-cover classes.

## Results (baseline CNN)
- Test accuracy: 96.0% (5,400 test images)
- Training accuracy: 99.7% (signs of mild overfitting)
- 2.0M parameters, about 4 minutes of training on a Colab T4 GPU (30 epochs)

## Notebooks
- `notebooks/02_eurosat_baseline.ipynb`: EuroSAT download, loading, preprocessing, and CNN training

## Setup
Runs on Google Colab with a GPU (connected through the Colab extension for VS Code). EuroSAT is downloaded from Hugging Face (`torchgeo/eurosat`) into Google Drive; the data is not stored in this repository.

## Next steps
- Batch normalization, data augmentation, and early stopping
- 13-band vs. RGB-only comparison
- Transfer learning (pretrained ResNet)
