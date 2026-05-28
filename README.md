# Satellite Road Extraction Project

A deep learning project for extracting roads from satellite imagery using semantic segmentation.

## Overview

This project uses the **DeepGlobe Road Extraction Dataset** from Kaggle and a **segmentation model (U-Net with ResNet backbone)** via `segmentation-models-pytorch` to detect and segment roads in high-resolution satellite images.

## Project Structure

```
Satellite_Imaging_project/
├── Road__extraction1.ipynb         # Main training & inference notebook
├── delhi.png                       # Sample satellite image (Delhi)
├── delhi_image.jpeg                # Delhi image (JPEG format)
├── final1.png                      # Final output/result image
├── test_cas2.png                   # Test case result
├── test_image with road mask.png   # Test image overlaid with road mask
├── requirements.txt                # Python dependencies
└── README.md                       # This file
```

## Dataset

- **Source**: [DeepGlobe Road Extraction Dataset](https://www.kaggle.com/datasets/balraj98/deepglobe-road-extraction-dataset) on Kaggle
- Satellite images paired with binary road mask annotations

## Model

- Architecture: **U-Net** with **ResNet** encoder
- Library: [`segmentation-models-pytorch`](https://github.com/qubvel/segmentation_models.pytorch)
- Framework: **PyTorch**

## Requirements

Install dependencies using:

```bash
pip install -r requirements.txt
```

## Usage

1. Clone this repository
2. Set up your Kaggle API credentials (`kaggle.json`)
3. Open `Road__extraction1.ipynb` in Jupyter or Google Colab
4. Run all cells sequentially

> **Note**: The notebook is designed to run on **Google Colab** for GPU support. The dataset is automatically downloaded from Kaggle inside the notebook.

## Results

Sample road extraction outputs are included in the repository:
- `final1.png` — segmentation output
- `test_cas2.png` — test case prediction
- `test_image with road mask.png` — overlay of predicted mask on test image

## Tech Stack

- Python 3.x
- PyTorch
- OpenCV
- segmentation-models-pytorch
- Matplotlib
- Kaggle API
