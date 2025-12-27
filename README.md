
# CIFAR-10 Image Transformations and Analysis with PyTorch

## Overview
This project demonstrates loading images from the CIFAR-10 dataset and applying various image preprocessing and augmentation techniques using PyTorch and Torchvision. Each transformation is visualized and analyzed.

## Requirements
- Python 3.x
- torch
- torchvision
- matplotlib
- numpy

```bash
pip install torch torchvision matplotlib numpy
Dataset
CIFAR-10 training dataset

Automatically downloaded to ./data

Two sample images used

Transformations
Resize to 64×64

Grayscale conversion (3 channels)

Random rotation (±45°)

Horizontal flip

Normalization to range [-1, 1]

Custom sharpening filter using convolution

Analysis
For each transformation:

Image visualization

Tensor shape

Minimum and maximum values

Visualization
Displayed using Matplotlib

Tensor format converted from (C, H, W) to (H, W, C)

Final Output
python
Copy code
Final tensor shape: [2, 3, 32, 32]
Learning Outcomes
Image preprocessing with torchvision

Data augmentation techniques

Custom convolution filters

Tensor inspection and visualization

License
Educational use with CIFAR-10 dataset
