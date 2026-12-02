---
layout: post
title: "AIPL: Auditable ADMET Screening Platform (Open Source)"
date: 2026-11-29 10:00:00 +01:00
image: /assets/images/blog/disease.png
author: Samer Kharboush
tags: [ADMET, MLOps, OpenSource]
description: "Open-source auditable ADMET screening platform: FastAPI, TypeScript, MLflow, DVC, Docker, strict typing, CI gates and conformal prediction."
---

AIPL is my open-source, auditable ADMET screening platform for early drug-discovery decisions, in active development. ADMET — absorption, distribution, metabolism, excretion and toxicity — screening decides which molecules move forward, so every number has to be trustworthy and reproducible.

### Engineering

The platform combines a FastAPI backend with a TypeScript frontend. Experiment tracking uses MLflow, data versioning uses DVC, and the whole stack ships as Docker images. Code quality is enforced with strict typing and CI gates, backed by roughly 390 tests.

### Honest evaluation

What sets AIPL apart is leakage validation. Before trusting any benchmark, it checks for data leakage between training and test sets; in my own testing it rejected 14 of 21 benchmark runs rather than report inflated metrics. Uncertainty on predictions is quantified with conformal prediction.

Source code: [github.com/SamerKharboush/AIPL](https://github.com/SamerKharboush/AIPL).