---
layout: post
title: "Computational Biology Side Projects: Cell Counting and Single-Cell RNA-seq"
date: 2026-11-19 10:00:00 +01:00
image: /assets/images/blog/disease.png
author: Samer Kharboush
tags: [Bioinformatics, ComputerVision]
description: "Computational biology side projects: AI microscopy cell counting (C-ResUNet/Swin-UNet) and single-cell RNA-seq with QLattice Feyn."
---

My pharmaceutical and biomedical background meets my machine learning in a set of computational biology side projects, available as open source.

### Advanced AI cell counting

A microscopy cell-counting pipeline combining classical image processing — Otsu thresholding and watershed — with deep-learning refinement for cell segmentation. Architectures include attention-based C-ResUNet and Swin-UNet. MLOps practices use MLflow for experiment tracking and DVC for data versioning, FastAPI for containerized serving, ONNX Runtime for inference, and unified data loading for LIVECell and COCO datasets. Repository: [AI-bio-cellcount](https://github.com/SamerKharboush/AI-bio-cellcount).

### Single-cell RNA-seq with QLattice Feyn

A quantitative single-cell RNA-seq analysis platform using the QLattice Feyn model to investigate patterns in cancer-treatment data. scikit-learn classification and regression models identify cellular outliers and detect anomalies in sequencing data, and Pandas Profiling is integrated for automated exploratory analysis of high-dimensional transcriptomics. Repository: [Single-Cell-RNA-seq-Feyn-Project](https://github.com/SamerKharboush/Single-Cell-RNA-seq-Feyn-Project).