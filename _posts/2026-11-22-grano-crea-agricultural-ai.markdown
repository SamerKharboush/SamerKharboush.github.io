---
layout: post
title: "Grano.it with CREA: Geospatial and Omics AI for Durum Wheat"
date: 2026-11-22 10:00:00 +01:00
image: /assets/images/portfolio/item-12.png
author: Samer Kharboush
tags: [Agriculture, Geospatial, Omics]
description: "Grano.it with CREA-CI: an advanced durum-wheat platform combining omics, geospatial data and predictive models for varietal selection and agronomic planning."
---

I developed geospatial and omics AI for Grano.it with CREA, building a platform that supports the durum-wheat supply chain from genetics through field decisions.

### Overview

Grano.it is an advanced platform for innovating the durum-wheat supply chain, combining omics (genomics, phenomics), high-throughput data acquisition, and IT hardware and software. The project is a Digimat S.p.A. initiative in partnership with CREA-CI (CREA Cereal and Industrial Crops research centre). My work is the machine-learning engine at its core: integrating heterogeneous data and producing predictive models that support farms, seed companies and processors.

### Goals

The strategic goal is to support farms, seed companies and processors with algorithms and predictive models that improve varietal selection, agronomic planning and input management — smart agriculture. Expected results are an integrated platform for heterogeneous data (omics, sensors, field systems); predictive models and decision support for varietal selection and agronomic planning; efficiency, sustainability and quality gains; a scalable, replicable architecture for other agri-food chains; and research-industry technology transfer.

### My role

I developed the geospatial and omics pipelines and the predictive models. On the machine-learning side, my delivered work includes the core ML engine for training, adapting and evaluating models that predict crop yield from satellite, soil and weather data, with a dual-path training system: supervised learning for regions with yield data, and unsupervised transfer learning with domain adaptation for new regions without yield records.

### Architecture

Raw geospatial data is converted into a feature store for training and prediction. The ML backbone is a dual-path adaptive training framework:

- **Base model** — supervised Temporal Fusion Transformer (TFT) training on fully labeled regions for multi-modal spatio-temporal yield forecasting.
- **User adaptation** — domain adaptation for unlabeled geographies: the base model generates pseudo-labels for the target region, combined supervised and pseudo-labeled training, and optional DANN-style adversarial alignment with gradient reversal for feature alignment. Two strategies are supported: lightweight feature alignment, and full unsupervised fine-tuning with pseudo-labels plus source supervision.

Training is configuration-driven and reproducible, with experiment management, checkpoint tracking, validation and logging; data integration includes genomics, phenomics and sensor data fused with satellite time series, soil composition and weather dynamics. High-throughput geospatial preprocessing uses Xarray and Dask so large multi-dimensional agricultural data can be processed without loading everything into memory at once, with standardised pipeline configuration so new data sources can be added without rewriting processing code. The ML engine sits alongside data-preprocessing components in the wider Grano.IT ecosystem, with inference serving and automated data acquisition as planned extensions.

### Tech stack

Python, Xarray, Dask, PyTorch Lightning, Temporal Fusion Transformer, DANN-style domain adaptation, scikit-learn, HDF5 feature stores, and geospatial/omics data pipelines. Geospatial preprocessing, experiment configuration in YAML, checkpoint tracking and metrics output are part of the delivered engineering. The exact serving stack of the private platform repository is not published.

### Results & achievements

No public accuracy or yield metrics are available for the platform, so results are stated as delivered capabilities. The platform integrates previously siloed measurements into one dataset; produces predictive models and decision support for varietal selection and agronomic planning; supports adaptation to new regions without yield records; and is designed to be scalable and replicable. The ML engine produces checkpoints, training logs and metrics, validates manifests and schemas, handles edge cases such as empty validation splits and missing checkpoint keys, and ships smoke tests. On the project level, the expected results listed by the partners are efficiency, sustainability and quality gains in the durum-wheat chain.

### Links

Digimat case study: [digimat.it/case_study/progetto-grano-it](https://www.digimat.it/case_study/progetto-grano-it/). The project repository is private.