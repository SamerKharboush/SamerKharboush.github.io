---
layout: post
title: "Space2Sea: Multi-Sensor Earth Observation for Maritime Protection"
date: 2026-11-28 10:00:00 +01:00
image: /assets/images/portfolio/item-12.png
author: Samer Kharboush
tags: [EarthObservation, SAR, DeepLearning]
description: "Space2Sea (EUR 1.04M PR FESR with CNR, TRL 7): a multi-sensor Earth Observation platform with Sentinel-1 dark-vessel detection, AIS matching, blockchain traceability and environment monitoring."
---

Space2Sea is a EUR 1.04M PR FESR project with CNR that I contribute to at Digimat: a multi-sensor Earth Observation platform for protecting coastal marine environments, built on Digital Twin paradigms with a data lake integrating Copernicus and Galileo data.

### Overview

Space2Sea is funded by Regione Lazio under the PR FESR 2021-2027 programme, in the RIS3 smart specialisation area "Aerospazio" with the cross-cutting theme "Economia del Mare", under the call "Riposizionamento competitivo RSI" (Policy Objective 1, Specific Objective 1.1). The project has a total admitted spend of EUR 1,040,630.11 (CUP F89J23001260007) and runs 2023–2025. Partners are Digimat S.p.A. (lead), Infoteam srl and CNR — Istituto sull'Inquinamento Atmosferico (CNR-IIA, research partner), with Lazio Innova also listed among the project's partners and commissioning bodies. The aim is a platform based on space technologies and blockchain to monitor, protect and enhance coastal and marine resources.

### Goals

The platform delivers three services:

- **S1 — monitoring of biological-stop (fermo biologico) areas** closed to fishing. SAR and AIS data are used to identify "dark vessels"; the service produces a daily report of fishing vessels longer than 10 m found in closed areas during the satellite pass (position, time, size), for the Tyrrhenian and Adriatic.
- **S2 — fishing traceability and certification of origin.** Catch and first-sale data are collected within 48 hours via fish markets, cross-referenced with AIS/VMS/eLogBook data, notarised on a public blockchain, and exposed to consumers through a QR code (developed by Infoteam).
- **S3 — marine and coastal environment monitoring.** Dune habitats (Sentinel-2/Landsat time series, NDVI/NDWI, VHR), Posidonia oceanica mapping (SVM, Random Forest), coastline extraction from SAR (COSMO-SkyMed) and UAV surveys, SAR sea-surface wind (SARWIND) and surface current (SARCURR) algorithms, water quality (Chl-a, SST, CDOM from the Copernicus Marine Service), UAV thermal/multispectral surveys and buoys.

### My role

My area is the S1 chain, plus deep learning and data fusion. I built the Sentinel-1 preprocessing pipeline, applied deep-learning ship detection (Swin Transformers on xView3), and developed the near-real-time AIS-matching microservices that correlate detections with AIS tracks. The S1 component chain is: a Copernicus client that searches and downloads Sentinel-1 data from ESA into the data lake; a Docker-based Sentinel-1 preprocessing stage; a machine-learning ship-detection stage on the preprocessed SAR; and an AIS-matching stage that correlates detections with AIS in a time window around acquisition, fed by an AIS supplier (a remote API for AIS by area and time, plus a local store); a Django web UI launches runs.

### Architecture

The platform is a Django portal with a plugin-management layer on a customised GeoNode project, using GeoServer, pyCSW and GeoWebCache, with PostgreSQL/PostGIS for vector data and object storage for raster, exposed through OGC WMS/WFS/WFS-T/CSW standards. S1, S2 and S3 are implemented as plugins, with a Celery task queue for asynchronous processing. My S1 preprocessing is a containerised pipeline: it takes Sentinel-1 IW GRD products, applies orbit correction, thermal and border noise removal, calibration to Gamma0 backscatter in dB, and terrain correction with a high-resolution DEM, and produces analysis-ready 10 m GeoTIFFs plus a combined land/infrastructure mask, aligned with the xView3 dataset specification. Ship detection uses a single-stage point-detection design with a high-resolution output map, an ensemble of models with test-time augmentation, and GPU post-processing, extended with Swin Transformer blocks, attention and feature fusion. AIS matching uses trajectory analysis (PyTSA, MovingPandas) to compare detected ship tracks against AIS tracks within configurable distance and time windows, with parallel processing, validation metrics and HTML reports.

### Tech stack

Python, Docker, Sentinel-1 (IW GRD), SAR, AIS, Swin Transformers, xView3, PyTorch, Django/GeoNode, GeoServer, pyCSW, GeoWebCache, PostgreSQL/PostGIS, Celery, OGC standards, blockchain (S2), Copernicus Marine Service, UAV surveys. The private repositories are not published.

### Results & achievements

The project has reached TRL 7 (operational in a real environment). Delivered capabilities: the three services S1–S3 as described; the S1 chain from Sentinel-1 download through preprocessing, deep-learning ship detection and AIS matching; a working data lake and portal architecture; and wide dissemination — a final workshop on 14 November 2025 at CNR-IIA Montelibretti, and presentations at Expo G7 Agricoltura e Pesca (Siracusa 2024), Aquafarm 2025, Ecomondo 2025, Blue Innovation Lab 2025, plus EGU 2024 and GIT 2023/2024/2025. The work led to published research I co-authored.

### Links

Project site: [space2sea.it](https://www.space2sea.it/). Digimat case study: [digimat.it/case_study/space2sea-s2s](https://www.digimat.it/case_study/space2sea-s2s/). Related publication: [Publication: A Technological Platform to Support Coastal Marine Environment Monitoring](/2026/11/26/publication-coastal-marine-environment-monitoring/). The SAR and AIS-matching repositories are private.