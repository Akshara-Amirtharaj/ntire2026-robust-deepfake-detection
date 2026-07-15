# NTIRE 2026 Robust Deepfake Detection using DINOv2

Deepfake detection using a frozen DINOv2 Vision Transformer with a lightweight MLP classifier.

---

## Overview

This repository contains our implementation developed for the **NTIRE 2026 Robust Deepfake Detection Challenge @ CVPR 2026**.

The proposed approach uses a pretrained **DINOv2 ViT-Small** backbone as a frozen feature extractor with a lightweight Multi-Layer Perceptron (MLP) classifier for binary deepfake detection.



## Model Pipeline

```
Input Image
      │
      ▼
Data Augmentation
      │
      ▼
Frozen DINOv2 ViT-Small
      │
      ▼
Global Average Pooling
      │
      ▼
MLP Classifier
      │
      ▼
Fake / Real
```

---

## Features

- DINOv2 ViT-Small Backbone
- Frozen Feature Extractor
- Lightweight MLP Head
- BCEWithLogitsLoss
- Adam Optimizer
- Data Augmentation
- Fast Inference
- Minimal Hyperparameter Tuning

---

## Dataset

The dataset was provided by the **NTIRE 2026 Robust Deepfake Detection Challenge**.

Due to competition licensing restrictions, the dataset is **not included** in this repository.

Expected directory structure:

```
trainval_data_final/
    train/
        real/
        fake/

    val/
        real/
        fake/
```

---

## Training Configuration

| Parameter | Value |
|------------|------|
| Backbone | DINOv2 ViT-Small |
| Optimizer | Adam |
| Learning Rate | 1e-4 |
| Loss | BCEWithLogitsLoss |
| Epochs | 20 |
| Batch Size | 16 |
| Image Size | 224×224 |

---

## Repository Structure

```
.
├── notebooks/
│   └── dino.ipynb
├── docs/
│   ├── IVP_Project_Report.pdf
│   └── NTIRE_Factsheet.pdf
├── trainval_data_final/
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Future Work

- Fine-tuning DINOv2
- Model Ensembling
- Frequency Domain Features
- LoRA Fine-tuning
- Test Time Augmentation

---

## Authors

Akshara V

Shiv Nadar University Chennai