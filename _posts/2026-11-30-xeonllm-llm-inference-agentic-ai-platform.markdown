---
layout: post
title: "XeonLLM: LLM Inference Engine and Agentic AI Platform"
date: 2026-11-30 10:00:00 +01:00
image: /assets/images/portfolio/item-11.jpg
author: Samer Kharboush
tags: [LLM, RAG, Agents, LLMOps]
description: "XeonLLM: production LLM inference and agentic AI platform at Digimat, and a native macOS app (v0.2.x) running open LLMs locally on Intel Macs with AMD GPUs."
---

XeonLLM is the LLM inference and agentic AI platform I build and own end to end at Digimat SPA, from architecture through production handover; its open-source face is a native macOS app that runs open LLMs locally on Intel Macs with AMD GPUs.

### Overview

XeonLLM spans two things. At Digimat it is a production LLM inference and serving platform with RAG, agentic workflows, fine-tuning and LLMOps. In public it is a native macOS (Swift/SwiftUI) app, GPL-3.0, that runs open LLMs entirely locally on Intel Macs with AMD GPUs via Metal — no cloud, no account, no per-token cost — at release v0.2.x. The app is a fork of ToshLLM by Engelbert Delgado; my fork adds the engine and hardware work for older Xeon-based Macs.

### Goals

The platform goal is production-grade LLM capability: inference and serving with optimisation, retrieval-augmented generation, multi-agent workflows, and evaluation and observability. The app goal is local, private inference on machines the mainstream engines mishandle: Intel Macs with discrete AMD GPUs, in particular the Mac Pro 6,1 with two FirePro D700 and AVX-without-AVX2 Xeons.

### My role

I own the platform end to end at Digimat — inference and serving, RAG and agents, LLMOps and deployment. On the app, I did the fork engineering: an AVX1-only engine build, 64-lane Metal kernels for GCN GPUs, two-card split modes, a VRAM placement rule, engine defect fixes, a macOS 26 SDK build fix, and flash-attention decode kernels.

### Architecture

The app manages llama.cpp's llama-server as a child process and talks to its OpenAI-compatible API; it bundles llama-server, llama-bench and llama-perplexity, a stable-diffusion.cpp image engine and a Whisper.cpp speech/subtitle studio. Features include persistent chat, Markdown, live tok/s, attachments and vision, conversation forking; a hardware-aware model manager (VRAM/RAM estimates, curated catalogue plus Hugging Face search); agent tools with per-step permission, sandboxed JavaScript and MCP servers; router mode and multiple servers; multi-GPU split (layer/tensor, eGPU); MoE-aware offload; speculative decoding; a built-in benchmark; and verified auto-update with rollback. On the platform side, the serving layer is Python and TypeScript with REST APIs and microservices over SQL/NoSQL pipelines; RAG uses Qdrant, GraphRAG and Self-RAG; agents use LangChain/LangGraph, ReAct, tool calling and multi-agent orchestration.

### Tech stack

Swift/SwiftUI and Metal (app); llama.cpp, stable-diffusion.cpp, Whisper.cpp; Python and TypeScript (platform); CUDA-level optimisation (quantization, batching, KV-cache tuning); Qdrant, GraphRAG, Self-RAG, LangChain/LangGraph; Docker, Kubernetes, Terraform, Harness CI/CD across AWS, Azure and GCP. Licence GPL-3.0; current release v0.2.x.

### Results & achievements

The app is released and benchmarked. All benchmarks are author-measured on the fork's machine (Mac Pro 6,1, Xeon E5-2697 v2, 64 GB, 2x FirePro D700), not a race against other hardware:

| Model (quant) | Upstream engine | XeonLLM |
|---|---|---|
| Qwen3-8B Q4_K_M, generation | 8.27 tok/s | 10.25 tok/s |
| Qwen3-8B Q4_K_M, prompt (pp2048) | 45.56 tok/s | 52.53 tok/s |
| Qwen3-4B Q4_K_M, generation | 14.14 tok/s | 16.71 tok/s |
| Qwen3-14B Q4_K_M, decode | 8.05 tok/s | 10.0 tok/s |
| Ornith-1.0-35B Q6_K (MoE), decode | 4.23 tok/s | ~14 tok/s |
| LFM3-1.7B F16 | does not load | loads and runs |

Release 0.2.2 raised Qwen3-8B from 10.22 to 14.74 tok/s on one D700. On the platform side, delivered capabilities include inference optimisation, RAG and multi-agent systems, LLMOps with regression and hallucination checks, tracing, monitoring and an Adaptive Auto-Harness, and deployment across AWS, Azure and GCP with runbooks and client handover.

### Links

Project site: [samerkharboush.github.io/xeonllm-site](https://samerkharboush.github.io/xeonllm-site/). Source: [github.com/SamerKharboush/xeonllm](https://github.com/SamerKharboush/xeonllm). Fork of [ToshLLM](https://github.com/engeldlgado/toshllm) by Engelbert Delgado.