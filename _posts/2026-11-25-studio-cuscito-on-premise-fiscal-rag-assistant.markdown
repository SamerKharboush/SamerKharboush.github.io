---
layout: post
title: "Studio Cuscito: On-Premise RAG Assistant for Fiscal Documentation"
date: 2026-11-25 10:00:00 +01:00
image: /assets/images/blog/Dall-e.png
author: Samer Kharboush
tags: [RAG, LLM]
description: "On-premise fiscal AI assistant for Studio Cuscito: hybrid vector/BM25 retrieval on Qdrant, LLM fine-tuning and prompt engineering."
---

I built an on-premise RAG assistant for Studio Cuscito that answers questions over complex fiscal documentation, with everything running on the client's own infrastructure.

### Retrieval

The assistant uses hybrid retrieval combining vector search with BM25 keyword matching on Qdrant. That matters for fiscal regulations, where exact terms, article numbers and section references carry as much weight as semantic meaning: a query about a specific deduction should not depend only on paraphrase similarity. Combining both signals makes the retrieved context far more reliable.

### LLM quality and privacy

On top of retrieval I applied LLM fine-tuning and prompt engineering to handle complex fiscal-regulation queries consistently, keeping the model grounded in the retrieved source material rather than guessing. The system runs fully on-premise, so no client documents leave the firm, which is usually the deciding constraint for accounting practices.