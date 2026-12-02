---
layout: post
title: "Space2Sea: Multi-Sensor Earth Observation for Maritime Protection"
date: 2026-11-28 10:00:00 +01:00
image: /assets/images/portfolio/item-12.png
author: Samer Kharboush
tags: [EarthObservation, SAR, DeepLearning]
description: "Space2Sea (EUR 1.04M PR FESR with CNR): multi-sensor Earth Observation and maritime AI, Sentinel-1, Swin Transformers and AIS matching."
---

Space2Sea is a EUR 1.04M PR FESR project with CNR that I contribute to at Digimat: a multi-sensor Earth Observation platform for protecting coastal marine environments.

### Multi-sensor fusion

The platform fuses satellite SAR, drone and in-situ observations. I built Dockerized Sentinel-1 preprocessing and applied Swin Transformers to xView3 for ship detection, feeding a data-fusion pipeline that combines heterogeneous sources into a consistent picture.

### Maritime AI in near real time

On top of the fused data I developed near-real-time AIS-matching microservices that match detected vessels against AIS tracks, supporting maritime resource protection and monitoring. The work is integrated into big-data and cloud infrastructure.

This project also led to published research I co-authored: [Publication: A Technological Platform to Support Coastal Marine Environment Monitoring](/2026/11/26/publication-coastal-marine-environment-monitoring/).

Links: [Project site](https://www.space2sea.it/) · [Digimat case study](https://www.digimat.it/case_study/space2sea-s2s/).