---
layout: post
title: "ENEA: IoT Telemetry and Reinforcement Learning for Decision Optimization"
date: 2026-11-23 10:00:00 +01:00
image: /assets/images/portfolio/item-9.png
author: Samer Kharboush
tags: [IoT, ReinforcementLearning]
description: "ENEA IoT work: asynchronous telemetry pipelines, regression, clustering and DQN reinforcement learning for dynamic decision optimization."
---

At ENEA I built an end-to-end asynchronous IoT acquisition and telemetry pipeline, then layered prediction and optimization on top of it so the data could drive action rather than just sit in storage.

### Data pipeline

The asynchronous acquisition layer uses Python aiohttp with ratelimiter for reliable collection, followed by cleaning and transformation with Pandas. Building it asynchronously matters because devices report at their own pace and bursts should not block the pipeline or lose samples. The result is steady, timely telemetry flow that downstream models can depend on.

### Prediction and optimization

On top of the telemetry I train regression and clustering models with scikit-learn to understand normal behaviour and group similar devices, then apply DQN reinforcement learning for dynamic decision optimization. Reinforcement learning fits here because the decisions are sequential and depend on the system's current state, not just on a single observation.