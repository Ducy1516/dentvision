# DentVision

Computer Vision for Intelligent Dental Image Analysis.

## Overview

DentVision is a research-oriented computer vision project
for automated analysis of panoramic dental X-rays.

The project starts with tooth detection, counting and
FDI numbering, with plans to extend toward instance
segmentation and wisdom tooth analysis.

## Project Roadmap

- [x] Collect pilot dental X-ray dataset
- [x] Develop an offline annotation tool
- [ ] Complete manual dental annotations
- [x] Train initial tooth detection model (Baseline A)
- [x] Implement automatic tooth counting
- [ ] Implement FDI numbering
- [ ] Develop tooth instance segmentation
- [ ] Explore wisdom tooth analysis
- [x] Evaluate Baseline A on validation data
- [ ] Evaluate on independent test data

## Annotation Tool

The offline annotation tool supports:

- Point annotation
- Bounding box annotation
- Polygon segmentation
- FDI tooth numbering
- Annotation progress tracking
- Local autosave
- JSON and CSV export

Open `tools/DentVision_Annotation_Final.html`
in a modern web browser to use the tool.

## Dataset

The initial pilot uses 20 panoramic dental X-rays
from the DENTEX Challenge 2023 dataset.

Source:
https://github.com/ibrahimethemhamamci/DENTEX

Raw medical images and private annotation data
are not distributed in this repository.

## Technologies

Technology stack:

- Python
- OpenCV
- PyTorch
- YOLO
- HTML, CSS and JavaScript

## Baseline A - Tooth Detection and Counting

### Dataset

| Partition | Images | Tooth annotations |
|---|---:|---:|
| Training | 450 | 12,811 |
| Validation | 73 | 2,074 |
| Total | 523 | 14,885 |

Source: [DENTEX Challenge 2023](https://github.com/ibrahimethemhamamci/DENTEX).

The held-out test set remains locked and has not been used
for training, model selection, or threshold calibration.

### Training Configuration

| Parameter | Value |
|---|---|
| Model | YOLOv8s |
| Initialization | COCO pretrained weights |
| Task | Single-class tooth detection |
| Input size | 1024 |
| GPU | NVIDIA Tesla T4 |
| Optimizer | AdamW |
| Initial learning rate | 0.001 |
| Batch size | 4 |
| Maximum epochs | 60 |
| Completed epochs | 25 |
| Best epoch | 10 |
| Early stopping patience | 15 |
| Random seed | 42 |
| Training duration | 17.78 minutes |

### Detection Performance

| Metric | Validation result |
|---|---:|
| Precision | 96.85% |
| Recall | 97.78% |
| F1-score | 97.32% |
| mAP50 | 98.18% |
| mAP75 | 58.40% |
| mAP50-95 | 56.34% |

### Tooth Counting Performance

| Metric | Fixed baseline | Calibrated baseline |
|---|---:|---:|
| Confidence threshold | 0.25 | 0.45 |
| NMS IoU threshold | 0.70 | 0.60 |
| MAE | 2.3562 | **0.5753** |
| RMSE | 3.1623 | **1.2163** |
| Exact count accuracy | 16.44% | **65.75%** |
| Within one tooth | 41.10% | **89.04%** |

Threshold calibration reduced the mean absolute counting
error by approximately 75.6% on the validation set.

![Baseline A performance](docs/baseline_a/figures/baseline_a_performance.png)

### Learning Curves

![Learning curves](docs/baseline_a/figures/learning_curves.png)

### Counting Error Analysis

![Counting analysis](docs/baseline_a/figures/counting_analysis.png)

### Reproducibility

- [Training and evaluation notebook](notebooks/DentVision_04_Baseline_A_Training.ipynb)
- [Baseline A research report](docs/baseline_a/DentVision_04_Baseline_A_Report.md)

### Limitations

- All reported metrics are obtained from the validation set.
- Counting thresholds were selected on the validation set.
- Independent test performance has not yet been established.
- Patient-level independence has not been confirmed.
- The model is not clinically validated.
- Raw radiographs, private annotations and trained checkpoints
  are not distributed in this repository.

## Project Status

Under active development.

This project is intended for educational and research
purposes only. It is not clinically validated and
must not be used for medical diagnosis.
