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
- [ ] Train tooth detection models
- [ ] Implement automatic tooth counting
- [ ] Implement FDI numbering
- [ ] Develop tooth instance segmentation
- [ ] Explore wisdom tooth analysis
- [ ] Evaluate model performance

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

Planned stack:

- Python
- OpenCV
- PyTorch
- YOLO
- HTML, CSS and JavaScript

## Project Status

Under active development.

This project is intended for educational and research
purposes only. It is not clinically validated and
must not be used for medical diagnosis.
