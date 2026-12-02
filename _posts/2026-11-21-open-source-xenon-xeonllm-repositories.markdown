---
layout: post
title: "Open Source: AIPL, Xenon, XeonLLM and Selected Repositories"
date: 2026-11-21 10:00:00 +01:00
image: /assets/images/blog/Dall-e.png
author: Samer Kharboush
tags: [OpenSource]
description: "Selected public repositories: AIPL, Xenon, XeonLLM, Dulabx, plus LLM, healthcare, bio and Earth Observation work."
---

A selection of my public work, all under my GitHub account, with a few notes on each.

### Overview

This is the index of my open-source work. The featured projects are the ones I consider most representative: AIPL, Xenon, XeonLLM and my startup Dulabx. Below them are the rest of my public repositories, grouped by domain, together with the private client and research repositories that are available on request.

### Goals

The goal of publishing this work is to make it usable and inspectable: each featured project solves a concrete problem (auditable drug screening, local voice-driven computer control, local LLM inference on old Macs, and a biotech-AI company), and the wider lists show the range of domains I work across — LLM and agents, healthcare and bio, machine learning and data science, Earth Observation, client projects and personal experiments.

### My role

Everything listed here is my own work, built and maintained under my GitHub account. The private repositories are client or research code that I can share on request.

### Architecture

The featured projects are self-contained applications or platforms rather than libraries: AIPL is a local-first screening and benchmark platform, Xenon is a local-first macOS agent, XeonLLM is a native macOS inference app, and Dulabx is a company repository that organises agent profiles and a charter. The remaining repositories are grouped below by domain.

### Tech stack

Python and TypeScript dominate, with PyTorch, FastAPI, Docker, Qdrant, LangChain/LangGraph, MLflow and DVC across the featured work; the domain lists span LLM tooling, medical and biological ML, classical data science, and Earth Observation (SAR, Sentinel-1, AIS).

### Results & achievements

The achievement here is the breadth of public, inspectable work: four featured projects with real users and releases (XeonLLM is at v0.2.x with published benchmarks; Xenon ships universal DMGs; AIPL has a completed 21-run benchmark campaign), plus a large body of supporting repositories across domains. Detailed results for the featured projects are in their own posts: [AIPL](/2026/11/29/aipl-auditable-admet-screening-platform/) and [XeonLLM](/2026/11/30/xeonllm-llm-inference-agentic-ai-platform/).

### Featured

- **AIPL** — auditable ADMET screening platform, in active development: [github.com/SamerKharboush/AIPL](https://github.com/SamerKharboush/AIPL). A reproducible, local-first platform for molecular screening and benchmark evaluation: it screens compound libraries, reports uncertainty and data-quality warnings, and traces every benchmark result back to its dataset digest, split, seed and model configuration. A leakage gate refuses runs whose splits fail, and conformal prediction quantifies uncertainty. See the [AIPL post](/2026/11/29/aipl-auditable-admet-screening-platform/).
- **Xenon** — smart agent companion for advanced computer use with real-time voice reactions, in active development: [github.com/SamerKharboush/Xenon](https://github.com/SamerKharboush/Xenon). A local-first macOS menu-bar pet that listens, transcribes locally with whisper-rs, thinks with an OpenAI-compatible model, speaks back with neural TTS, and drives the Mac through a ReAct agent loop with computer-control tools. It adds an MCP client, built-in web tools and a five-state pet interface.
- **XeonLLM** — native macOS app that runs open LLMs locally on Intel Macs with AMD GPUs: [github.com/SamerKharboush/xeonllm](https://github.com/SamerKharboush/xeonllm) · [project site](https://samerkharboush.github.io/xeonllm-site/). A GPL-3.0 fork of ToshLLM that bundles a patched llama.cpp engine, adds an AVX1 build and 64-lane Metal kernels for GCN GPUs, and manages models, agents, MCP servers and benchmarks with no cloud, no account and no per-token cost. See the [XeonLLM post](/2026/11/30/xeonllm-llm-inference-agentic-ai-platform/).
- **Dulabx** — my startup, under construction: [github.com/Dulabx-company](https://github.com/Dulabx-company). Biotech-AI B2B for computational biology service teams, operated as a solo company by a roster of seven Hermes agents covering orchestration, finance and compliance, engineering, research, sales, marketing and QA. The company charter, agent profiles and dispatcher configuration live in the [dulabx repository](https://github.com/SamerKharboush/dulabx).

### Links

#### LLM and agents

- [xeonllm-site](https://github.com/SamerKharboush/xeonllm-site)
- [llama-beast-mode](https://github.com/SamerKharboush/llama-beast-mode)
- [intellama](https://github.com/SamerKharboush/intellama)
- [-beast-cli](https://github.com/SamerKharboush/-beast-cli)
- [Xenon](https://github.com/SamerKharboush/Xenon)

#### Healthcare and bio

- [AIPL](https://github.com/SamerKharboush/AIPL)
- [Medicai](https://github.com/SamerKharboush/Medicai)
- [Cardiotect](https://github.com/SamerKharboush/Cardiotect)
- [CAD](https://github.com/SamerKharboush/CAD)
- [ECG](https://github.com/SamerKharboush/ECG)
- [TCGA-OMICS-](https://github.com/SamerKharboush/TCGA-OMICS-)
- [Single-Cell-RNA-seq-Feyn-Project](https://github.com/SamerKharboush/Single-Cell-RNA-seq-Feyn-Project)
- [single-cell-RNA](https://github.com/SamerKharboush/single-cell-RNA)
- [Biological-Sequence](https://github.com/SamerKharboush/Biological-Sequence)
- [Antibiotic-DNA-resistant-sequence](https://github.com/SamerKharboush/Antibiotic-DNA-resistant-sequence)
- [Disease-diagnosing-Prediction](https://github.com/SamerKharboush/Disease-diagnosing-Prediction)
- FHIR-API (private, available on request)
- AI-bio-cellcount (private, available on request)
- chemops (private, available on request)
- Brain-Tumor-prediction (private, available on request)

#### Machine learning and data science

- [GAN](https://github.com/SamerKharboush/GAN)
- [insurace-gan](https://github.com/SamerKharboush/insurace-gan)
- [Insurance-Cost-Prediction](https://github.com/SamerKharboush/Insurance-Cost-Prediction)
- [Recommendation-System-ML-DL](https://github.com/SamerKharboush/Recommendation-System-ML-DL)
- [Recommendation-DeepLearning-System-](https://github.com/SamerKharboush/Recommendation-DeepLearning-System-)
- [ds_salary_proj](https://github.com/SamerKharboush/ds_salary_proj)
- [amazonsales](https://github.com/SamerKharboush/amazonsales)
- [luxury](https://github.com/SamerKharboush/luxury)

#### Earth Observation

- SAR_preprocess (private, available on request)
- SAR-MPS (private, available on request)
- ship-ais-matching (private, available on request)

#### Client projects

- Enea (private, available on request) — ENEA
- Enea-main-git (private, available on request) — ENEA
- Grano (private, available on request) — Grano.it / CREA
- studio-cuscito-backend (private, available on request) — Studio Cuscito
- studio-cuscito-ml-models (private, available on request) — Studio Cuscito
- studio-cuscito-infrastructure (private, available on request) — Studio Cuscito
- studio-cuscito-chat-widget (private, available on request) — Studio Cuscito
- studio-cuscito-operator-dashboard (private, available on request) — Studio Cuscito
- studio-cuscito-doc (private, available on request) — Studio Cuscito
- ec4u-fhir (private, available on request)

#### Startup

- [dulabx](https://github.com/SamerKharboush/dulabx) — Dulabx, biotech-AI B2B for computational biology service teams
- [Dulabx-company](https://github.com/Dulabx-company) (organization, under construction)

#### Personal and other projects

- [Mega](https://github.com/SamerKharboush/Mega)
- lumora (private, available on request)
- zephyr (private, available on request)
- Glimpse (private, available on request)
- Weepy (private, available on request)
- GhostChat (private, available on request)
- AI-Mood-Mirror (private, available on request)
- automation (private, available on request)
- yummy (private, available on request)
- yummy-platform (private, available on request)
- yum-quest-quest (private, available on request)
- inv (private, available on request)
- reem-samer (private, available on request)

More repositories on my profile: [github.com/SamerKharboush?tab=repositories](https://github.com/SamerKharboush?tab=repositories).