# DentVision — Baseline A Experiment Report

## 1. Experiment Overview

- Experiment: baseline_a_yolov8s_1024_seed42_20261225_150633
- Architecture: YOLOv8s
- Task: Single-class tooth detection and counting
- Pretrained weights: COCO
- Framework: Ultralytics 8.4.255
- GPU: NVIDIA Tesla T4

## 2. Dataset

| Partition | Images | Bounding boxes |
|---|---:|---:|
| Training | 450 | 12,811 |
| Validation | 73 | 2,074 |
| Test (locked) | 66 | 1,903 |

Pilot holdout and quarantine partitions were excluded.

## 3. Training Configuration

| Parameter | Value |
|---|---|
| Image size | 1024 |
| Batch size | 4 |
| Maximum epochs | 60 |
| Completed epochs | 25 |
| Best epoch | 10 |
| Optimizer | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.0005 |
| Seed | 42 |
| Early stopping patience | 15 |
| Training duration | 17.78 minutes |

A successful smoke test was performed before training.

The official experiment was initialized independently
from COCO-pretrained weights.

Conservative augmentation and the observed default
low-probability Albumentations transforms were used.

## 4. Detection Performance

Evaluated on the validation partition using best.pt.

| Metric | Value |
|---|---:|
| Precision | 96.85% |
| Recall | 97.78% |
| F1-score | 97.32% |
| mAP50 | 98.18% |
| mAP75 | 58.40% |
| mAP50-95 | 56.34% |

## 5. Tooth Counting Performance

| Metric | Fixed | Calibrated |
|---|---:|---:|
| Confidence | 0.25 | 0.45 |
| NMS IoU | 0.70 | 0.60 |
| MAE | 2.3562 | 0.5753 |
| RMSE | 3.1623 | 1.2163 |
| Exact Count Accuracy | 16.44% | 65.75% |
| Within-1 Accuracy | 41.10% | 89.04% |

Post-processing calibration reduced validation MAE
by 75.58% without retraining the model.

## 6. Object-Level Failure Analysis

Confidence-ordered one-to-one diagnostic matching
was performed at IoU >= 0.50 using the calibrated
counting configuration.

| Metric | Count |
|---|---:|
| True positives | 2032 |
| False positives | 64 |
| False negatives | 42 |
| Exact-count images with detection errors | 7 |

Observed challenges include crowded teeth, overlapping
structures, localization errors, and possible confusion
with tooth-like restorative structures.

Dental interpretation and annotation-policy review are
required to confirm these observations.

## 7. Research Limitations

- All reported performance is based on validation data.
- Counting thresholds were selected on the same validation set.
- Independent test evaluation has not been performed.
- Patient-level independence could not be verified.
- Near-duplicate image analysis remains incomplete.
- Potential annotation ambiguities require expert review.
- Only one random seed and model configuration were evaluated.
- Early learning curves suggest localization overfitting.

## 8. Conclusion

YOLOv8s provides a promising initial baseline for tooth
detection and counting on panoramic dental radiographs.

Future work will investigate FDI numbering, instance
segmentation, annotation review, and independent test
evaluation.

DentVision is a research prototype and is not intended
for clinical diagnosis.

## 9. Dataset Attribution

Dataset: DENTEX Challenge 2023.

Official source:
https://github.com/ibrahimethemhamamci/DENTEX

Raw radiographs and private annotations are not distributed
with this report.
