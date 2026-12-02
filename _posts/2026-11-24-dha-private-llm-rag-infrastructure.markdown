---
layout: post
title: "DHA: Private, Containerized LLM and RAG Infrastructure"
date: 2026-11-24 10:00:00 +01:00
image: /assets/images/portfolio/item-11.jpg
author: Samer Kharboush
tags: [LLM, RAG, FastAPI]
description: "Private containerized LLM/RAG infrastructure: FastAPI, LangChain, Ollama local inference, Redis session state, Whisper speech-to-text."
---

For DHA I built a private, containerized LLM/RAG infrastructure that runs entirely locally, giving the team real-time chat grounded in their own documents without sending data to external services.

### Backend

The containerized RAG backend uses FastAPI for the service layer and LangChain for orchestration, with Ollama serving local LLM inference. Redis holds state and supports real-time chat sessions, so conversations survive restarts and multiple users can be served without a shared external database. Retrieval keeps answers grounded in the user's own documents rather than the model's memory.

### Speech and packaging

Whisper provides speech-to-text so users can speak to the assistant instead of typing, which matters for hands-busy workflows. Everything is packaged with Docker for reproducible, on-premise deployment, so the same image can be moved between environments without rebuilding it by hand. The result is a system a client can host themselves and still extend.